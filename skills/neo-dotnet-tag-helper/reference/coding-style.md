# .NET Tag Helper Coding Style & Advanced Patterns

This guide defines advanced coding styles and implementation patterns for ASP.NET Core Tag Helpers, specifically targeting complex UI components, extending built-in behaviors, and frontend asset management mechanisms. **When developing Tag Helpers, developers MUST refer to the implementation patterns in Section 3 to ensure adherence to these standards.**

## 1. Inheriting and Extending Built-in Tag Helpers

When you need to customize standard form elements (e.g., `<select>`), prioritize inheriting from built-in Tag Helpers (e.g., `SelectTagHelper`). This retains official logic for `id` and `name` generation, as well as strongly-typed model validation (`data-val-*`).

### Implementation Key Points:
- The constructor must inject the dependencies required by the base class (e.g., `IHtmlGenerator`).
- Explicitly set `output.TagName`; otherwise, the browser will output custom tag names (e.g., `<category-select>`).
- Call `await base.ProcessAsync(context, output)` so the base class handles native attribute binding.

## 2. Mandatory Custom Tag Helper Properties & Asset Management

To ensure consistency, performance, and maintainability across custom UI components, implement the following properties and logic:

### 2.1 Mandatory Properties

1. **`asp-for` (Model Binding)**:
   Support strong typing by including a `ModelExpression` property (inherited from `SelectTagHelper`/`InputTagHelper`, or explicitly declared on standalone `TagHelper` classes).
   ```csharp
   [HtmlAttributeName("asp-for")]
   public ModelExpression? For { get; set; }
   ```

2. **CSS Class Handling (UI Class)**:
   Provide a default CSS class. If the user specifies a custom class in HTML:
   - If identical to the default, keep the default.
   - Otherwise, **append** it to the default class with a single space separator.
   ```csharp
   [HtmlAttributeName("class")]
   public string? CssClass { get; set; }

   protected void ProcessCssClass(TagHelperOutput output, string defaultClass)
   {
       var trimmed = CssClass?.Trim();
       if (string.IsNullOrEmpty(trimmed) || trimmed == defaultClass)
       {
           output.Attributes.SetAttribute("class", defaultClass);
       }
       else
       {
           output.Attributes.SetAttribute("class", $"{defaultClass} {trimmed}");
       }
   }
   ```

3. **`AutoLoadAssets` (Asset Management)**:
   Include a boolean property controlling automatic resource loading, defaulting to `true`.
   ```csharp
   /// <summary>
   /// Whether to automatically load corresponding JS and CSS. Default is true.
   /// </summary>
   [HtmlAttributeName("auto-load-assets")]
   public bool AutoLoadAssets { get; set; } = true;
   ```

### 2.2 Inheritance and Composition Standards

1. **Independent Tag Helpers**: Any standalone custom Tag Helper representing a single UI control (e.g., a specialized dropdown) MUST inherit from the corresponding built-in ASP.NET Core Tag Helper (`SelectTagHelper`, `InputTagHelper`, etc.) to reuse framework model binding and validation.
2. **Composite Tag Helpers**: For components aggregating multiple elements (e.g., a search form):
   - **Internal Elements**: Implement with built-in C# UI Tag Helpers (`InputTagHelper`, `SelectTagHelper`) or `IHtmlGenerator` when no `ModelExpression` is bound.
   - **Outer Container (`div-class`)**: Allow users to pass a custom CSS class via `div-class`.
   - **CSS Consistency**: Follow **Section 2.1.2** so the default container class is preserved or appended rather than overwritten.

### 2.3 Mandatory Asset Loading Pattern

When `AutoLoadAssets` is `true`, register resources with versioning and per-request deduplication:

- **Version Management**: Always use `IFileVersionProvider.AddFileVersionToPath` for cache busting.
- **Deduplication & Injection**: Use `HttpContext.AddStyle` and `HttpContext.AddScript` (Section 3) so assets render only once per page.

```csharp
public override async Task ProcessAsync(TagHelperContext context, TagHelperOutput output)
{
    // ... UI Generation Logic ...

    if (AutoLoadAssets)
    {
        var httpContext = ViewContext.HttpContext;
        var requestPathBase = httpContext.Request.PathBase;

        string versionedCss = _fileVersionProvider.AddFileVersionToPath(requestPathBase, "/css/components/my-component.css");
        string versionedJs = _fileVersionProvider.AddFileVersionToPath(requestPathBase, "/js/components/my-component.js");

        httpContext.AddStyle($"<link rel=\"stylesheet\" href=\"{versionedCss}\" />", "MyComponentKey");
        httpContext.AddScript($"<script src=\"{versionedJs}\"></script>", "MyComponentKey");
    }
}
```

## 3. Examples (Generic, NRT-Safe)

### 3.1 Extending a Built-in Dropdown

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.TagHelpers;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace MyApp.Web.TagHelpers;

public abstract class BaseSelectTagHelper(IHtmlGenerator generator) : SelectTagHelper(generator)
{
    [HtmlAttributeName("placeholder")]
    public string? Placeholder { get; set; }

    public override async Task ProcessAsync(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "select";
        output.TagMode = TagMode.StartTagAndEndTag;

        await base.ProcessAsync(context, output);

        var existingClass = output.Attributes["class"]?.Value?.ToString();
        output.Attributes.SetAttribute(
            "class",
            string.IsNullOrEmpty(existingClass) ? "form-control" : $"{existingClass} form-control");

        if (!string.IsNullOrWhiteSpace(Placeholder))
        {
            var option = new TagBuilder("option");
            option.Attributes["value"] = string.Empty;
            option.InnerHtml.Append(Placeholder.Trim());
            output.Content.AppendHtml(option);
        }

        await GenerateOptionsAsync(output);
    }

    protected abstract Task GenerateOptionsAsync(TagHelperOutput output);
}

public interface ICategoryService
{
    Task<IReadOnlyList<SelectListItem>> GetActiveCategoriesAsync(bool includeInactive, CancellationToken cancellationToken);
}

[HtmlTargetElement("category-select")]
public sealed class CategorySelectTagHelper(
    ICategoryService categoryService,
    IHtmlGenerator generator) : BaseSelectTagHelper(generator)
{
    [HtmlAttributeName("include-inactive")]
    public bool IncludeInactive { get; set; }

    protected override async Task GenerateOptionsAsync(TagHelperOutput output)
    {
        var selectedValue = For?.Model?.ToString();
        var ct = ViewContext.HttpContext.RequestAborted;
        var items = await categoryService.GetActiveCategoriesAsync(IncludeInactive, ct);

        foreach (var item in items)
        {
            var option = new TagBuilder("option");
            option.Attributes["value"] = item.Value;
            if (string.Equals(item.Value, selectedValue, StringComparison.Ordinal))
            {
                option.Attributes["selected"] = "selected";
            }
            option.InnerHtml.Append(item.Text);
            output.Content.AppendHtml(option);
        }
    }
}
```

### 3.2 Composite Search TagHelper with Model Binding & Auto-Loaded Assets

```csharp
using Microsoft.AspNetCore.Html;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.TagHelpers;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace MyApp.Web.TagHelpers;

[HtmlTargetElement("combo-search-bar")]
public sealed class ComboSearchBarTagHelper(
    IHtmlGenerator generator,
    IFileVersionProvider fileVersionProvider) : TagHelper
{
    private const string DefaultContainerClass = "combo-search-container";

    [HtmlAttributeName("auto-load-assets")]
    public bool AutoLoadAssets { get; set; } = true;

    [HtmlAttributeName("asp-for-start-date")]
    public ModelExpression? ForStartDate { get; set; }

    [HtmlAttributeName("asp-for-category")]
    public ModelExpression? ForCategory { get; set; }

    [HtmlAttributeName("div-class")]
    public string? ContainerClass { get; set; }

    [HtmlAttributeNotBound]
    [ViewContext]
    public ViewContext ViewContext { get; set; } = null!;

    public override async Task ProcessAsync(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "div";
        output.TagMode = TagMode.StartTagAndEndTag;

        var trimmedContainer = ContainerClass?.Trim();
        var finalContainerClass = string.IsNullOrEmpty(trimmedContainer) || trimmedContainer == DefaultContainerClass
            ? DefaultContainerClass
            : $"{DefaultContainerClass} {trimmedContainer}";
        output.Attributes.SetAttribute("class", finalContainerClass);

        var startDateId = TagBuilder.CreateSanitizedId(ForStartDate?.Name ?? "Search_StartDate", "_");
        var categoryId = TagBuilder.CreateSanitizedId(ForCategory?.Name ?? "Search_Category", "_");

        var group = new TagBuilder("div");
        group.AddCssClass("input-group");
        group.InnerHtml.AppendHtml(CreateLabel("Start Date"));
        group.InnerHtml.AppendHtml(await CreateInputAsync(ForStartDate, "date", "form-control", startDateId));
        group.InnerHtml.AppendHtml(CreateLabel("Category"));
        group.InnerHtml.AppendHtml(await CreateSelectAsync(ForCategory, "form-control", categoryId, []));

        var button = new TagBuilder("button");
        button.Attributes["type"] = "button";
        button.AddCssClass("btn btn-primary");
        button.InnerHtml.Append("Search");
        group.InnerHtml.AppendHtml(button);

        output.Content.SetHtmlContent(group);

        if (AutoLoadAssets)
        {
            var httpContext = ViewContext.HttpContext;
            var pathBase = httpContext.Request.PathBase;
            var cssPath = fileVersionProvider.AddFileVersionToPath(pathBase, "/css/components/combo-search-bar.css");
            var jsPath = fileVersionProvider.AddFileVersionToPath(pathBase, "/js/components/combo-search-bar.js");

            httpContext.AddStyle($"<link rel=\"stylesheet\" href=\"{cssPath}\" />", nameof(ComboSearchBarTagHelper));
            httpContext.AddScript($"<script src=\"{jsPath}\"></script>", nameof(ComboSearchBarTagHelper));
        }
    }

    private static TagBuilder CreateLabel(string text)
    {
        var span = new TagBuilder("span");
        span.AddCssClass("input-group-text");
        span.InnerHtml.Append(text);
        return span;
    }

    private async Task<IHtmlContent> CreateInputAsync(ModelExpression? modelExpr, string inputType, string cssClass, string sanitizedId)
    {
        if (modelExpr is null)
        {
            return generator.GenerateTextBox(
                ViewContext,
                null,
                sanitizedId,
                null,
                null,
                new { @class = cssClass, id = sanitizedId, type = inputType });
        }

        var helper = new InputTagHelper(generator)
        {
            For = modelExpr,
            InputTypeName = inputType,
            ViewContext = ViewContext
        };
        var tagOutput = new TagHelperOutput(
            "input",
            [],
            (_, _) => Task.FromResult<TagHelperContent>(new DefaultTagHelperContent()));
        tagOutput.Attributes.SetAttribute("id", sanitizedId);
        tagOutput.Attributes.SetAttribute("class", cssClass);

        var tagContext = new TagHelperContext([], new Dictionary<object, object>(), Guid.NewGuid().ToString());
        await helper.ProcessAsync(tagContext, tagOutput);
        return tagOutput;
    }

    private async Task<IHtmlContent> CreateSelectAsync(
        ModelExpression? modelExpr,
        string cssClass,
        string sanitizedId,
        IEnumerable<SelectListItem> items)
    {
        if (modelExpr is null)
        {
            return generator.GenerateSelect(
                ViewContext,
                null,
                sanitizedId,
                sanitizedId,
                items,
                allowMultiple: false,
                new { @class = cssClass, id = sanitizedId });
        }

        var helper = new SelectTagHelper(generator)
        {
            For = modelExpr,
            Items = items,
            ViewContext = ViewContext
        };
        var tagOutput = new TagHelperOutput(
            "select",
            [],
            (_, _) => Task.FromResult<TagHelperContent>(new DefaultTagHelperContent()));
        tagOutput.Attributes.SetAttribute("id", sanitizedId);
        tagOutput.Attributes.SetAttribute("class", cssClass);

        var tagContext = new TagHelperContext([], new Dictionary<object, object>(), Guid.NewGuid().ToString());
        await helper.ProcessAsync(tagContext, tagOutput);
        return tagOutput;
    }
}
```

### 3.3 Automatic Frontend Asset Loading and Deduplication

When a Tag Helper depends on specific JavaScript or CSS, register resources in `HttpContext.Items` using explicit keys so repeated tags render each asset only once per request.

```csharp
using Microsoft.AspNetCore.Html;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc.Razor;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace MyApp.Web.Extensions;

public static class HtmlAssetExtensions
{
    public static void AddScript(this HttpContext httpContext, string scriptTag, string? key = null)
        => AddAsset(httpContext, "_script_", scriptTag, key);

    public static void AddStyle(this HttpContext httpContext, string styleTag, string? key = null)
        => AddAsset(httpContext, "_style_", styleTag, key);

    public static IHtmlContent RenderScripts(this IHtmlHelper htmlHelper)
        => RenderAssets(htmlHelper, "_script_");

    public static IHtmlContent RenderStyles(this IHtmlHelper htmlHelper)
        => RenderAssets(htmlHelper, "_style_");

    private static void AddAsset(HttpContext httpContext, string prefix, string markup, string? key)
    {
        var storageKey = prefix + (key ?? Guid.NewGuid().ToString());
        if (httpContext.Items.ContainsKey(storageKey))
        {
            return;
        }

        httpContext.Items[storageKey] = new Func<object?, HelperResult>(_ =>
            new HelperResult(writer =>
            {
                writer.Write(markup);
                return Task.CompletedTask;
            }));
    }

    private static IHtmlContent RenderAssets(IHtmlHelper htmlHelper, string prefix)
    {
        foreach (var entry in htmlHelper.ViewContext.HttpContext.Items)
        {
            if (entry.Key is string key &&
                key.StartsWith(prefix, StringComparison.Ordinal) &&
                entry.Value is Func<object?, HelperResult> template)
            {
                htmlHelper.ViewContext.Writer.Write(template(null));
            }
        }

        return HtmlString.Empty;
    }
}
```
