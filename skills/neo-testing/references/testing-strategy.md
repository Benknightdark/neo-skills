# 測試策略與分層

## 先決定失敗在哪一層可以被觀察

依測試金字塔原則，用大量快速的單元測試覆蓋邏輯分支，讓少量端對端測試守住關鍵旅程。依風險與維護成本調整數量，無須設定固定比例。

以「訂單滿 500 元免運」為例，假設門檻包含 500 元，金額單位為整元。

| 要防止的錯誤 | 層級 | 驗證方式 |
| --- | --- | --- |
| 門檻比較運算錯誤 | 單元 | 分別輸入 499、500、501 元，預期依序不免運、免運、免運 |
| 訂單儲存後遺失運費欄位 | 整合 | 經實際資料存取介面寫入並讀回測試訂單，核對運費 |
| 使用者看到的金額與送出的訂單不一致 | 端對端 | 結帳一筆符合免運的訂單，核對結帳頁與訂單明細的運費及總額 |

若替換相依元件會讓目標錯誤無法發生，就保留該元件並提高測試層級。只有必須經過完整旅程才能看見的風險才需要端對端案例。

## 評估漏測風險

從未覆蓋的分支、近期缺陷與關鍵交易開始，逐一確認是否有能辨識錯誤的斷言。即使某行已執行，也要問「若回傳值錯了，哪一個案例會失敗？」遵守專案已有的覆蓋率門檻，避免為追求百分之百而加入沒有預期結果的案例。

## 延伸閱讀

- [測試金字塔實務](https://martinfowler.com/articles/practical-test-pyramid.html)
- [軟體測試指南](https://martinfowler.com/testing/)
- [單元測試最佳做法](https://learn.microsoft.com/zh-tw/dotnet/core/testing/unit-testing-best-practices)
- [程式碼覆蓋率實務](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html)
- [Testing Library 指導原則](https://testing-library.com/docs/guiding-principles/)
- [Playwright 最佳做法](https://playwright.dev/docs/best-practices)
- [Cypress 最佳做法](https://docs.cypress.io/app/core-concepts/best-practices)
