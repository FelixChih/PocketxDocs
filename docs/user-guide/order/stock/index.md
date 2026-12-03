# 證券

下單前，請先登入並激活憑證。

## 激活憑證

=== "Python"

    ```python
    api.activate_ca(
        ca_path=r"D:\TWCA\YOUR_PERSON_ID.pfx",
        ca_passwd="YOUR_CA_PASSWORD",
        person_id="YOUR_PERSON_ID",
    )
    ```

    ```text
    簽章憑證 生效日：
    20241107104927

    簽章憑證 到期日：
    20241121235959
    ```

=== "C#"

    激活憑證的寫法見 [登入](../../login/index.md) 範例中的 `ca_activate`。

## 委託單

=== "Python"

    ```
    price (float or int): 價格
    quantity (int): 委託數量。整股為張數，零股為股數
    action (pk.constant.Action): {Buy: 買, Sell: 賣}
    price_type (pk.constant.StockPriceType): {LMT: 限價, MKT: 市價, FLT: 平盤, LMU: 漲停, LMD: 跌停}
    order_type (pk.constant.OrderType): {ROD, IOC, FOK}
    order_lot (pk.constant.StockOrderLot): {Common: 整股, Fixing: 定盤, Odd: 盤後零股, IntradayOdd: 盤中零股, BlockTrade: 鉅額}
    order_cond (pk.constant.StockOrderCond): 預設 Cash（現股）
    daytrade_short (bool): 預設 False
    account (Account): 下單帳號。未帶入時，證券單使用 api.stock_account
    custom_field (str): 備註
    ```

=== "C#"

    ```
    price (float or int): 價格
    quantity (int): 委託數量
    action (Action): {Buy: 買, Sell: 賣}
    price_type (StockPriceType): {LMT: 限價, MKT: 市價, MKP: 範圍市價}
    order_type (OrderType): 委託類別 {ROD, IOC, FOK}
    order_cond (StockOrderCond): {Cash:現股, MarginTrading:融資, ShortSelling:融券}(目前只支持Cash)
    order_lot (StockOrderLot): {Common:整股, Fixing:定盤, Odd:盤後零股, IntradayOdd:盤中零股}
    daytrade_short (DayTradeShort): 現沖 {Yes, No}
    account (:obj:Account): 下單帳號  
    custom_field (string): 備註
    ca (binary): the ca of this order
    ```

## 下單

下單時請提供商品檔與委託單。

=== "Python"

    ```python
    contract = api.Contracts.Stocks["0056"]
    order = api.Order(
        quantity=2,
        price=36.8,
        action=pk.constant.Action.Buy,
        price_type=pk.constant.StockPriceType.LMT,
        order_type=pk.constant.OrderType.ROD,
        order_lot=pk.constant.StockOrderLot.Common,
        custom_field="test",
        account=api.stock_account,
    )
    print(order)
    trade = api.place_order(contract, order)
    print(trade)
    ```

    `print(order)`：

    ```text
    action=<Action.Buy: 'Buy'> price=36.8 quantity=2 account=StockAccount(person_id='YOUR_PERSON_ID', broker_id='6620', account_id='YOUR_ACCOUNT_ID', signed=True, username='USERNAME', nanoid='YOUR_NANOID') custom_field='test' price_type=<StockPriceType.LMT: 'LMT'> order_type=<OrderType.ROD: 'ROD'> order_lot=<StockOrderLot.Common: 'Common'>
    ```

    `print(trade)`：

    ```text
    contract=Stock(exchange=<Exchange.TSE: 'TSE'>, code='0056', symbol='TSE0056', name='元大高股息', category='0', limit_up=44.44, limit_down=36.36, update_date='20240719') order=Order(action=<Action.Buy: 'Buy'>, price=36.8, quantity=2, account=StockAccount(person_id='YOUR_PERSON_ID', broker_id='6620', account_id='YOUR_ACCOUNT_ID', signed=True, username='USERNAME', nanoid='YOUR_NANOID'), custom_field='test', price_type=<StockPriceType.LMT: 'LMT'>, order_type=<OrderType.ROD: 'ROD'>, order_lot=<StockOrderLot.Common: 'Common'>, id='trade_test_01', seqno='_', ordno='_', seq=100200, entid='CA115') status=OrderStatus(id='trade_test_01', status=<Status.Submitted: 'Submitted'>, status_code='00', msg='已處理 YOUR_ACCOUNT_ID 的 0056，價格為 36.8，數量為 2（整張）', order_datetime=datetime.datetime(2024, 11, 14, 3, 40, 47, 885784), order_quantity=2, act=<Act.O: '新單'>)
    ```

    下單後主控台還會收到委託回報，見 [委託回報](../../callback/index.md)。

=== "C#"

    ```C#
    var contract = pocketx.Contracts.Stocks["TSE"]["0050"];
    ```

    ```C#
    var order = new StockOrder()
    {
        price = <price>,
        quantity = <qty>,
        action = Action.Buy,
        price_type = StockPriceType.LMT,
        order_type = OrderType.ROD,
        order_lot = orderLot,
        daytrade_short = DayTradeShort.No,
        custom_field = "Test",
    };
    var trade = pocketx.PlaceOrder(contract, order);
    ```

    ```C#
        {
        "contract":{
            "security_type":"STK",
            "code":"0050",
            "symbol":"TSE0050",
            "exchange":"TSE",
            "limit_up":70.8,
            "limit_down":58.0,
            "reference":0.0,
            "margin_trading_balance":0,
            "short_selling_balance":0,
            "update_date":"2025/10/31",
            "category":"00",
            "day_trade":"2",
            "name":"元大台灣50",
            "target_code":""
        },
        "order":{
            "action":"Buy",
            "price":60.0,
            "quantity":3,
            "price_type":"LMT",
            "order_type":"ROD",
            "order_lot":"Common",
            "order_cond":"Cash",
            "daytrade_short":0,
            "id":"",
            "seqno":"484614",
            "ordno":"CL561",
            "account":"<your-account_msg>",
            "custom_field":"Test",
            "ca":"..."
        },
        "status":{
            "id":"",
            "status":"Submitted",
            "status_code":"00",
            "order_datetime":"20251031100509",
            "msg":"已處理 9802243 的 0050，價格為 60.0，數量為 3 (整張)",
            "modified_ts":0.0,
            "modified_price":0.0,
            "order_quantity":3000,
            "cancel_quantity":0,
            "act":0,
            "deals":null
        }
    }
    ```

## 改價

零股不得改價。

=== "Python"

    ```python
    trade = api.update_order(trade=trade, price=36.9)
    print(trade)
    ```

    ```text
    contract=Stock(exchange=<Exchange.TSE: 'TSE'>, code='0056', symbol='TSE0056', name='元大高股息', category='0', limit_up=44.44, limit_down=36.36, update_date='20240719') order=Order(action=<Action.Buy: 'Buy'>, price=36.8, quantity=2, account=StockAccount(person_id='YOUR_PERSON_ID', broker_id='6620', account_id='YOUR_ACCOUNT_ID', signed=True, username='USERNAME', nanoid='YOUR_NANOID'), custom_field='test', price_type=<StockPriceType.LMT: 'LMT'>, order_type=<OrderType.ROD: 'ROD'>, order_lot=<StockOrderLot.Common: 'Common'>) status=OrderStatus(id='update_test_01', status=<Status.Submitted: 'Submitted'>, status_code='00', msg='已更新 YOUR_ACCOUNT_ID 的 0056，價格為 36.9（整股）', order_datetime=datetime.datetime(2024, 11, 14, 3, 42, 55, 88975), modified_price=36.9, order_quantity=2, act=<Act.R: '改價'>)
    ```

=== "C#"

    ```C#
    var updatedTrade = pocketx.UpdateOrder(trade, price: 51.0, quantity: 0);
    ```

    ```json
    {
        "contract":{
            "security_type":"STK",
            "code":"0050",
            "symbol":"TSE0050",
            "exchange":"TSE",
            "limit_up":70.8,
            "limit_down":58.0,
            "reference":0.0,
            "margin_trading_balance":0,
            "short_selling_balance":0,
            "update_date":"2025/10/31",
            "category":"00",
            "day_trade":"2",
            "name":"元大台灣50",
            "target_code":""
        },
        "order":{
            "action":"Buy",
            "price":60.0,
            "quantity":3,
            "price_type":"LMT",
            "order_type":"ROD",
            "order_lot":"Common",
            "order_cond":"Cash",
            "daytrade_short":"",
            "id":"",
            "seqno":"484614",
            "ordno":"CL561",
            "account":"<your-account-info>",
            "custom_field":"Test",
            "ca":"..."
            },
        "status":{
            "id":"",
            "status":"Submitted",
            "status_code":"00",
            "order_datetime":"20251031100509",
            "msg":"已處理 9802243 的 0050，價格為 60.0，數量為 3 (整張)",
            "modified_ts":0.0,
            "modified_price":0.0,
            "order_quantity":3000,
            "cancel_quantity":0,
            "act":0,
            "deals":null
        }
    }
    ```

## 改量

改量只能減少原委託單的委託數量。

=== "Python"

    ```python
    trade = api.update_order(trade=trade, qty=1)
    print(trade)
    ```

    ```text
    contract=Stock(exchange=<Exchange.TSE: 'TSE'>, code='0056', symbol='TSE0056', name='元大高股息', category='0', limit_up=44.44, limit_down=36.36, update_date='20240719') order=Order(action=<Action.Buy: 'Buy'>, price=36.8, quantity=2, account=StockAccount(person_id='YOUR_PERSON_ID', broker_id='6620', account_id='YOUR_ACCOUNT_ID', signed=True, username='USERNAME', nanoid='YOUR_NANOID'), custom_field='test', price_type=<StockPriceType.LMT: 'LMT'>, order_type=<OrderType.ROD: 'ROD'>, order_lot=<StockOrderLot.Common: 'Common'>) status=OrderStatus(id='update_test_01', status=<Status.Submitted: 'Submitted'>, status_code='00', msg='已更新 YOUR_ACCOUNT_ID 的 0056，數量為 1（整股）', order_datetime=datetime.datetime(2024, 11, 14, 3, 51, 6, 821466), order_quantity=2, cancel_quantity=1, act=<Act.M: '改量'>)
    ```

=== "C#"

    ```C#
    var updatedTrade2 = pocketx.UpdateOrder(trade, price: 0, quantity: 2);
    ```

## 刪單

=== "Python"

    ```python
    trade = api.cancel_order(trade=trade)
    print(trade)
    ```

    ```text
    contract=Stock(exchange=<Exchange.TSE: 'TSE'>, code='0056', symbol='TSE0056', name='元大高股息', category='0', limit_up=44.44, limit_down=36.36, update_date='20240719') order=Order(action=<Action.Buy: 'Buy'>, price=36.8, quantity=2, account=StockAccount(person_id='YOUR_PERSON_ID', broker_id='6620', account_id='YOUR_ACCOUNT_ID', signed=True, username='USERNAME', nanoid='YOUR_NANOID'), custom_field='test', price_type=<StockPriceType.LMT: 'LMT'>, order_type=<OrderType.ROD: 'ROD'>, order_lot=<StockOrderLot.Common: 'Common'>) status=OrderStatus(id='update_test_01', status=<Status.Cancelled: 'Cancelled'>, status_code='00', msg='已取消 YOUR_ACCOUNT_ID 的 0056，數量為 0（整股）', order_datetime=datetime.datetime(2024, 11, 14, 3, 53, 46, 212219), order_quantity=2, cancel_quantity=1, act=<Act.C: '刪單'>)
    ```

=== "C#"

    ```C#
    var updatedTrade2 = pocketx.UpdateOrder(trade, price: 0, quantity: 2);
    ```

## 分層放行

金額達到分層上限時，先申請放行，等到放行回報成功後，再以同一個商品與委託單下單。申請放行不需要憑證，也不會送出委託。請先登入；登入後的委託訂閱要保持連線，才能收到放行回報。

Python 請使用 `pocketx` 0.0.6 以上。C# 請使用 `PocketxSDK` 1.0.0-dev.54 以上。參數與下單相同：整股的 `quantity` 是張數，零股是股數。

申請當下的回應，和稍後的放行回報是兩段。申請成功時，函式回傳「已送出放行申請，等待放行結果」，並帶有 `seqNo`。未達階層、或對方視為重複送件時，函式會丟出例外，訊息為對方回覆的內容。放行結果稍後以 `SRELEASE` 送到 [委託回報](../../callback/index.md)。`Approved` 之後，再呼叫原本的下單；下單仍要激活憑證。

=== "Python"

    ```python
    contract = api.Contracts.Stocks["2330"]
    order = api.Order(
        price=1000,
        quantity=55,
        action=pk.constant.Action.Buy,
        price_type=pk.constant.StockPriceType.LMT,
        order_type=pk.constant.OrderType.ROD,
        order_lot=pk.constant.StockOrderLot.Common,
        account=api.stock_account,
    )
    result = api.apply_risk_release(contract, order)
    print(result["status_"]["message"])
    print(result["response_"]["seqNo"])
    ```

    上面這筆整股 55 張、價格 1000，送出的股數是 55,000。成功時 `status_.message` 為「已送出放行申請，等待放行結果」。

=== "C#"

    ```C#
    var contract = pocketx.Contracts.Stocks["TSE"]["2330"];
    var order = new StockOrder()
    {
        price = 1000,
        quantity = 55,
        action = Action.Buy,
        price_type = StockPriceType.LMT,
        order_type = OrderType.ROD,
        order_lot = StockOrderLot.Common,
        account = pocketx.StockAccount,
    };
    var result = pocketx.ApplyRiskRelease(contract, order);
    ```

    成功時回傳 JSON，`status_.message` 為「已送出放行申請，等待放行結果」，`response_.seqNo` 為這次申請序號。失敗時丟出例外，訊息以 `ApplyRiskRelease Failed:` 開頭。

### 達到分層上限時會收到什麼

**1. 下單被擋下：委託回報 `OrderFailed`**

委託金額超過分層上限時，這筆委託不會成立，客戶會收到 `OrderFailed` 委託回報：

- Python：`stat` 為 `OrderState.OrderFailed`。
- C#：`OrderState` 為 `OrderState.OrderFailed`。
- `msg.operation.op_code` 為 `Failed`，`msg.operation.op_msg` 為「超過分層負責限制，今日BS累計委託金額」。

**2. 申請放行的回應**

申請放行（`apply_risk_release` / `ApplyRiskRelease`）的回應如下：

| 情況 | 回應 |
|---|---|
| 申請成功 | 回傳 `status_.message` 為「已送出放行申請，等待放行結果」，並有 `response_.seqNo`。結果稍後以 `SRELEASE` 回報。 |
| 上游回覆「不需審核」（這筆不需要放行同意） | 丟出例外，訊息為上游回覆的內容。這筆不需要放行，不會有 `SRELEASE` 回報，不必等待。 |
| 重複送件 | 丟出例外，訊息為上游回覆的內容。 |
| 其他錯誤 | 丟出例外，訊息包含錯誤說明。 |
| 申請頻率超過上限（每位登入使用者每秒 2 次） | Python：印出「請求超過流量限制，請稍後再試。」，並回傳 `None`，不會丟出例外。C#：丟出 `ApplyRiskRelease Failed: Too Many Requests`。 |

**3. 放行結果：`SRELEASE` 回報**

放行結果會以 `SRELEASE` 送到 [委託回報](../../callback/index.md)：

- `Approved`：已放行。請以同一個商品與委託單再下單，下單仍要激活憑證。
- `Rejected`：未放行。這筆委託不會被放行，請勿直接重送下單。

**建議處理流程**

1. 下單收到 `OrderFailed`，且 `op_msg` 為分層上限的訊息時，改為申請放行。
2. 申請成功後，等待 `SRELEASE` 回報。
3. 收到 `Approved` 後，以同一個商品與委託單再下單。
4. 收到 `Rejected` 時，不再下這筆委託。
5. 遇到頻率上限時，請稍候再申請。Python 請檢查 `apply_risk_release` 的回傳值是否為 `None`；C# 則會丟出例外。
