# 版本說明

## Python pocketx 0.0.6

## C# PocketxSDK 1.0.0-dev.54

- 新增分層放行申請。參數與證券下單相同，不需要憑證，也不會送出委託。
- Python：`apply_risk_release(contract, order)`
- C#：`ApplyRiskRelease(contract, order)`
- 放行結果以 `SRELEASE` 送到委託回報。Python 的 `stat` 為 `OrderState.RiskRelease`。C# 的 `OrderState` 新增 `RiskRelease`。
- 看到 `Approved` 後，請自行用同一個商品與委託單下單。
