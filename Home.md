### Release Notes

##### 2020.7.7 Three APIs Were Modified and Added Parameters

- sendOrder
- modifyOrder
- closeTrade

##### 2021.2.22 Added One API to Improve the Performance

- getCurrentTick

##### 2021.3.3 Two APIs Were Modified

1. registerIndicator

> We Added three parameters to this API. They are all callback functions: **OnInit**, **OnDeinit**, and **OnRender**. We added them to extend the functions in Fintechee and make our indicators much easier to manage and monitor. When you add an indicator to the chart, the "OnInit" callback function would be called. When you remove an indicator from the chart, the "OnDeinit" function would be called. After the main callback function is called, the "OnRender" function would be triggered. The "OnRender" function is very useful to add your own renderer to the platform. Our platform's renderer is based on D3js. If you are not familiar with it, you can use other alternative JS chart systems, such as ChartJS.
And, these callback functions are new features, other platforms have no these parameters. Fortunately, this API is compatible with the older versions, so, you don't need to modify your old indicators.

2. registerEA

> We added one more parameter to this API, it's a callback function to receive a message when the transaction was triggered. For example, if you send an order to the backend, you don't need to block your process. Everything on our platform is ASYNC. So, you can continue to do analysis and just make this callback function available to wait for the notification from the backend. If the order is filled and a new trade is opened, then you will get notified.
And, this callback function is a new feature, other platforms have no this parameter. Fortunately, this API is compatible with the older versions, so, you don't need to modify your old EAs.

##### 2022.11.2 One API Was Added

launchEA

> This API helps you with batch automation. You can call this API to launch several different EAs and combine them into a workflow.

## Functions

<dl>
<dt><a href="#popupMessage">popupMessage(message)</a></dt>
<dd><p>Common Function SDK |
This function pops up a message.</p>
</dd>
<dt><a href="#popupWarningMessage">popupWarningMessage(message)</a></dt>
<dd><p>Common Function SDK |
This function pops up a warning message.</p>
</dd>
<dt><a href="#popupErrorMessage">popupErrorMessage(message)</a></dt>
<dd><p>Common Function SDK |
This function pops up an error message.</p>
</dd>
<dt><a href="#printMessage">printMessage(message)</a></dt>
<dd><p>Common Function SDK |
This function prints a message.</p>
</dd>
<dt><a href="#printWarningMessage">printWarningMessage(message)</a></dt>
<dd><p>Common Function SDK |
This function prints a warning message.</p>
</dd>
<dt><a href="#printErrorMessage">printErrorMessage(message)</a></dt>
<dd><p>Common Function SDK |
This function prints an error message.</p>
</dd>
<dt><a href="#registerIndicator">registerIndicator(indiName, indiDesc, indicatorFunction, paramsTemplate, extParamDataInputTmpl, extParamDataOutputTmpl, whereToRenderTmpl, initFunction, deinitFunction, renderFunction)</a></dt>
<dd><p>Indicator SDK |
This function registers an indicator.</p>
</dd>
<dt><a href="#unregisterIndicator">unregisterIndicator(indiName)</a></dt>
<dd><p>Indicator SDK |
This function unregisters an indicator.</p>
</dd>
<dt><a href="#getIndiName">getIndiName(context)</a> ⇒ <code>string</code></dt>
<dd><p>Indicator SDK |
This function gets the name of this indicator.</p>
</dd>
<dt><a href="#setIndiShift">setIndiShift(context, name, shift)</a></dt>
<dd><p>Indicator SDK |
This function sets the shift value of the data output of this indicator.</p>
</dd>
<dt><a href="#getIndiParameter">getIndiParameter(context, paramName)</a> ⇒ <code>number</code> | <code>string</code></dt>
<dd><p>Indicator SDK |
This function gets the parameter&#39;s value of this indicator.</p>
</dd>
<dt><a href="#getDataInput">getDataInput(context, index)</a> ⇒ <code>array</code></dt>
<dd><p>Indicator SDK |
This function gets the data input.</p>
</dd>
<dt><a href="#getDataOutput">getDataOutput(context, name)</a> ⇒ <code>array</code></dt>
<dd><p>Indicator SDK |
This function gets the data output.</p>
</dd>
<dt><a href="#getCalculatedLength">getCalculatedLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>Indicator SDK |
This function gets the length of the data to be calculated.</p>
</dd>
<dt><a href="#registerEA">registerEA(eaName, eaDesc, paramsTemplate, initFunction, deinitFunction, onTickFunction, onTransactionFunction)</a></dt>
<dd><p>EA SDK |
This function registers an EA.</p>
</dd>
<dt><a href="#unregisterEA">unregisterEA(eaName)</a></dt>
<dd><p>EA SDK |
This function unregisters an EA.</p>
</dd>
<dt><a href="#launchEA">launchEA(eaName, params)</a></dt>
<dd><p>EA SDK |
This function launches the specific EA.
Phase (this API&#39;s scope): No limitation, but please note that DO NOT call this API in the OnTick function.</p>
</dd>
<dt><a href="#getEAName">getEAName(context)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the name of this EA.</p>
</dd>
<dt><a href="#getPendingOrdersListLength">getPendingOrdersListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the length of the pending orders list.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getCancelledOrdersListLength">getCancelledOrdersListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the length of the cancelled orders(including the rejected orders) list.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPendingOrder">getPendingOrder(context, selector)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK |
This function gets the pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOrderId">getOrderId(order)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the order ID of the specific pending order or cancelled order or rejected order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPrice">getPrice(order)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the price of the specific pending order or cancelled order or rejected order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getTime">getTime(order)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the time(UTC time stamp) of the specific pending order or cancelled order or rejected order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getLots">getLots(order)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the volume lots(or the bet per pip when it comes to Spread Betting) of the specific pending order or cancelled order or rejected order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getExpiration">getExpiration(order)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the expiration of the specific pending order or cancelled order or rejected order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenTradesListLength">getOpenTradesListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the length of the open trades list.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getHistoryTradesListLength">getHistoryTradesListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the length of the historical trades list.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenTrade">getOpenTrade(context, selector)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK |
This function gets the open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getBrokerName">getBrokerName(orderOrTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the broker name of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getAccountId">getAccountId(orderOrTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the account ID of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getTradeId">getTradeId(trade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the trade ID of the specific open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getSymbolName">getSymbolName(orderOrTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the symbol name of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenPrice">getOpenPrice(trade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the open price of the specific open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenTime">getOpenTime(trade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the open time(UTC time stamp) of the specific open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOrderType">getOrderType(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the order type(buy or sell) of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenLots">getOpenLots(trade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the volume lots(or the bet per pip when it comes to Spread Betting) of the specific open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getTakeProfit">getTakeProfit(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the take profit of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getStopLoss">getStopLoss(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the stop loss of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getUnrealizedPL">getUnrealizedPL(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the unrealized profit or loss of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getSwapPoint">getSwapPoint(trade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the swap point of the specific open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getCommission">getCommission(trade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the commission of the specific open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPL">getPL(trade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the PL(profit or loss) of the specific historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getMagicNumber">getMagicNumber(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the magic number of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getComment">getComment(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the comment of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getQuotes">getQuotes(context, brokerName, accountId, symbolName)</a></dt>
<dd><p>EA SDK |
This function declares the quotes of which symbol to get.
Phase (this API&#39;s scope): init</p>
</dd>
<dt><a href="#getBid">getBid(context, brokerName, accountId, symbolName)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the bid of the specific symbol.
Phase (this API&#39;s scope): onTick</p>
</dd>
<dt><a href="#getAsk">getAsk(context, brokerName, accountId, symbolName)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the ask of the specific symbol.
Phase (this API&#39;s scope): onTick</p>
</dd>
<dt><a href="#getCurrentTick">getCurrentTick(context)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK |
This function gets the current tick data that triggered the onTick event.
Phase (this API&#39;s scope): onTick</p>
</dd>
<dt><a href="#sendOrder">sendOrder(brokerName, accountId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment, magicNumber, expiration)</a></dt>
<dd><p>EA SDK |
This function sends an order to the market.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#modifyOrder">modifyOrder(brokerName, accountId, orderId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment, magicNumber, expiration)</a></dt>
<dd><p>EA SDK |
This function sends an order to the market to replace the specific order that the order ID refers to.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#cancelOrder">cancelOrder(brokerName, accountId, orderId)</a></dt>
<dd><p>EA SDK |
This function cancels the specific pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#modifyTpSlOfTrade">modifyTpSlOfTrade(brokerName, accountId, tradeId, takeProfit, stopLoss)</a></dt>
<dd><p>EA SDK |
This function modifies the take profit or stop loss of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#closeTrade">closeTrade(brokerName, accountId, tradeId, price, slippage)</a></dt>
<dd><p>EA SDK |
This function closes the specific open trade by sending a market order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getEAParameter">getEAParameter(context, paramName)</a> ⇒ <code>number</code> | <code>string</code></dt>
<dd><p>EA SDK |
This function gets parameter&#39;s value of EA.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getChartHandle">getChartHandle(context, brokerName, accountId, symbolName, timeFrame)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the handle of the specific chart.
Phase (this API&#39;s scope): init</p>
</dd>
<dt><a href="#getIndicatorHandle">getIndicatorHandle(context, brokerName, accountId, symbolName, timeFrame, indiName, params)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the handle of the specific indicator.
Phase (this API&#39;s scope): init</p>
</dd>
<dt><a href="#getData">getData(context, handle, name)</a> ⇒ <code>array</code></dt>
<dd><p>EA SDK |
This function gets the data of the specific handle.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getAccountsListLength">getAccountsListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK |
This function gets the length of the list of the accounts that have been signed in.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getAccount">getAccount(context, selector)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK |
This function gets the account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getBrokerNameOfAccount">getBrokerNameOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the broker name of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getAccountIdOfAccount">getAccountIdOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the account ID of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getCurrencyOfAccount">getCurrencyOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the currency name of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getToFixedOfAccount">getToFixedOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the number to fixed-point of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getBalanceOfAccount">getBalanceOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the balance of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPLOfAccount">getPLOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the profit and loss statement of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getUnrealizedPLOfAccount">getUnrealizedPLOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the unrealized profit and loss statement of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getEquityOfAccount">getEquityOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the equity of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getMarginUsedOfAccount">getMarginUsedOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the margin used of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getMarginAvailableOfAccount">getMarginAvailableOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the margin available of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#setOptimizationResult">setOptimizationResult(context, result)</a></dt>
<dd><p>EA SDK |
This function sets the result for the optimization.
Phase (this API&#39;s scope): deinit</p>
</dd>
<dt><a href="#getLatestTransBrokerName">getLatestTransBrokerName(context)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the broker name of the latest transaction that triggered the onTransaction event.
Phase (this API&#39;s scope): onTick | onTransaction | deinit</p>
</dd>
<dt><a href="#getLatestTransAccountId">getLatestTransAccountId(context)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the account ID of the latest transaction that triggered the onTransaction event.
Phase (this API&#39;s scope): onTick | onTransaction | deinit</p>
</dd>
<dt><a href="#getLatestTransId">getLatestTransId(context)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the ID of the latest transaction that triggered the onTransaction event.
Phase (this API&#39;s scope): onTick | onTransaction | deinit</p>
</dd>
<dt><a href="#getLatestTransType">getLatestTransType(context)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK |
This function gets the type of the latest transaction that triggered the onTransaction event.
Phase (this API&#39;s scope): onTick | onTransaction | deinit</p>
</dd>
<dt><a href="#getLatestTrans">getLatestTrans(context)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK |
This function gets the latest transaction that triggered the onTransaction event.
Phase (this API&#39;s scope): onTick | onTransaction | deinit</p>
</dd>
</dl>

<a name="popupMessage"></a>

## popupMessage(message)
Common Function SDK |
This function pops up a message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> |

<a name="popupWarningMessage"></a>

## popupWarningMessage(message)
Common Function SDK |
This function pops up a warning message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> |

<a name="popupErrorMessage"></a>

## popupErrorMessage(message)
Common Function SDK |
This function pops up an error message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> |

<a name="printMessage"></a>

## printMessage(message)
Common Function SDK |
This function prints a message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> |

<a name="printWarningMessage"></a>

## printWarningMessage(message)
Common Function SDK |
This function prints a warning message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> |

<a name="printErrorMessage"></a>

## printErrorMessage(message)
Common Function SDK |
This function prints an error message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> |

<a name="registerIndicator"></a>

## registerIndicator(indiName, indiDesc, indicatorFunction, paramsTemplate, extParamDataInputTmpl, extParamDataOutputTmpl, whereToRenderTmpl, initFunction, deinitFunction, renderFunction)
Indicator SDK |
This function registers an indicator.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| indiName | <code>string</code> | - the name of this indicator |
| indiDesc | <code>string</code> | - the description of this indicator |
| indicatorFunction | <code>function</code> | - the function of this indicator (e.g. function (context) {}) |
| paramsTemplate | <code>array</code> | - the parameters of this indicator (the range MUST be filled with null if the type is PARAMETER.STRING) 	e.g. 	[{ 		name: "factor", 		value: 1, 		required: true, 		type: PARAMETER.NUMBER, 		range: [0, 1] 	}, 	{ 		name: "checked", 		value: true, 		required: false, 		type: PARAMETER.BOOLEAN, 		range: null 	}] |
| extParamDataInputTmpl | <code>array</code> | - the maps of the data input of this indicator and the index 	e.g. 	[{ 		name: DATA_NAME.CLOSE, 		index: 1 	}] |
| extParamDataOutputTmpl | <code>array</code> | - the setting for the output of this indicator 	e.g. 	[{ 		name: "x", 		visible: true, 		renderType: RENDER_TYPE.LINE, 		color: "steelblue" 	}] |
| whereToRenderTmpl | <code>number</code> | - WHERE_TO_RENDER.CHART_WINDOW or WHERE_TO_RENDER.SEPARATE_WINDOW |
| initFunction | <code>function</code> | - the init function of this indicator (e.g. function (context) {}) |
| deinitFunction | <code>function</code> | - the deinit function of this indicator (e.g. function (context) {}) |
| renderFunction | <code>function</code> | - the render function of this indicator (e.g. function (context) {}) |

<a name="unregisterIndicator"></a>

## unregisterIndicator(indiName)
Indicator SDK |
This function unregisters an indicator.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| indiName | <code>string</code> | - the name of an indicator |

<a name="getIndiName"></a>

## getIndiName(context) ⇒ <code>string</code>
Indicator SDK |
This function gets the name of this indicator.

**Kind**: global function  
**Returns**: <code>string</code> - the name of this indicator.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the indicatorFunction |

<a name="setIndiShift"></a>

## setIndiShift(context, name, shift)
Indicator SDK |
This function sets the shift value of the data output of this indicator.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the indicatorFunction |
| name | <code>string</code> | - specifies the name of the data output of this indicator |
| shift | <code>string</code> | - specifies the shift value of the data output of this indicator |

<a name="getIndiParameter"></a>

## getIndiParameter(context, paramName) ⇒ <code>number</code> \| <code>string</code>
Indicator SDK |
This function gets the parameter's value of this indicator.

**Kind**: global function  
**Returns**: <code>number</code> \| <code>string</code> - the value of the specified parameter.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the indicatorFunction |
| paramName | <code>string</code> | - the name of the specified parameter |

<a name="getDataInput"></a>

## getDataInput(context, index) ⇒ <code>array</code>
Indicator SDK |
This function gets the data input.

**Kind**: global function  
**Returns**: <code>array</code> - the data input of this indicator.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the indicatorFunction |
| index | <code>number</code> | - specifies the index of the data input of this indicator |

<a name="getDataOutput"></a>

## getDataOutput(context, name) ⇒ <code>array</code>
Indicator SDK |
This function gets the data output.

**Kind**: global function  
**Returns**: <code>array</code> - the data output of this indicator.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the indicatorFunction |
| name | <code>string</code> | - specifies the name of the data output of this indicator |

<a name="getCalculatedLength"></a>

## getCalculatedLength(context) ⇒ <code>number</code>
Indicator SDK |
This function gets the length of the data to be calculated.

**Kind**: global function  
**Returns**: <code>number</code> - the length of the data to be calculated.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the indicatorFunction |

<a name="registerEA"></a>

## registerEA(eaName, eaDesc, paramsTemplate, initFunction, deinitFunction, onTickFunction, onTransactionFunction)
EA SDK |
This function registers an EA.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| eaName | <code>string</code> | - the name of this EA |
| eaDesc | <code>string</code> | - the description of this EA |
| paramsTemplate | <code>array</code> | - the parameters of this EA (the range MUST be filled with null if the type is PARAMETER.STRING) 	e.g. 	[{ 		name: "factor", 		value: 1, 		required: true, 		type: PARAMETER.NUMBER, 		range: [0, 1] 	}, 	{ 		name: "checked", 		value: true, 		required: false, 		type: PARAMETER.BOOLEAN, 		range: null 	}] |
| initFunction | <code>function</code> | - the init function of this EA (e.g. function (context) {}) |
| deinitFunction | <code>function</code> | - the deinit function of this EA (e.g. function (context) {}) |
| onTickFunction | <code>function</code> | - the onTick function of this EA (e.g. function (context) {}) |
| onTransactionFunction | <code>function</code> | - the onTransaction function of this EA (e.g. function (context) {}) |

<a name="unregisterEA"></a>

## unregisterEA(eaName)
EA SDK |
This function unregisters an EA.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| eaName | <code>string</code> | - the name of this EA |

<a name="launchEA"></a>

## launchEA(eaName, params)
EA SDK |
This function launches the specific EA.
Phase (this API's scope): No limitation, but please note that DO NOT call this API in the OnTick function.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| eaName | <code>string</code> | - the name of the specific EA |
| params | <code>array</code> | - the parameters of the specific EA  e.g.  [{    name: "param1",    value: 666  }] |

<a name="getEAName"></a>

## getEAName(context) ⇒ <code>string</code>
EA SDK |
This function gets the name of this EA.

**Kind**: global function  
**Returns**: <code>string</code> - the name of this EA.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |

<a name="getPendingOrdersListLength"></a>

## getPendingOrdersListLength(context) ⇒ <code>number</code>
EA SDK |
This function gets the length of the pending orders list.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of the pending orders list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |

<a name="getCancelledOrdersListLength"></a>

## getCancelledOrdersListLength(context) ⇒ <code>number</code>
EA SDK |
This function gets the length of the cancelled orders(including the rejected orders) list.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of the cancelled orders(including the rejected orders) list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |

<a name="getPendingOrder"></a>

## getPendingOrder(context, selector) ⇒ <code>object</code>
EA SDK |
This function gets the pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>object</code> - the pending order.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of parameter of the onTickFunction |
| selector | <code>number</code> | - the index of the pending order |

<a name="getOrderId"></a>

## getOrderId(order) ⇒ <code>string</code>
EA SDK |
This function gets the order ID of the specific pending order or cancelled order or rejected order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the order ID.  

| Param | Type | Description |
| --- | --- | --- |
| order | <code>object</code> | - the specific pending order or cancelled order or rejected order |

<a name="getPrice"></a>

## getPrice(order) ⇒ <code>number</code>
EA SDK |
This function gets the price of the specific pending order or cancelled order or rejected order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the price.  

| Param | Type | Description |
| --- | --- | --- |
| order | <code>object</code> | - the specific pending order or cancelled order or rejected order |

<a name="getTime"></a>

## getTime(order) ⇒ <code>number</code>
EA SDK |
This function gets the time(UTC time stamp) of the specific pending order or cancelled order or rejected order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the time(UTC time stamp).  

| Param | Type | Description |
| --- | --- | --- |
| order | <code>object</code> | - the specific pending order or cancelled order or rejected order |

<a name="getLots"></a>

## getLots(order) ⇒ <code>number</code>
EA SDK |
This function gets the volume lots(or the bet per pip when it comes to Spread Betting) of the specific pending order or cancelled order or rejected order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the volume lots(or the bet per pip when it comes to Spread Betting).  

| Param | Type | Description |
| --- | --- | --- |
| order | <code>object</code> | - the specific pending order or cancelled order or rejected order |

<a name="getExpiration"></a>

## getExpiration(order) ⇒ <code>number</code>
EA SDK |
This function gets the expiration of the specific pending order or cancelled order or rejected order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the expiration.  

| Param | Type | Description |
| --- | --- | --- |
| order | <code>object</code> | - the specific pending order or cancelled order or rejected order |

<a name="getOpenTradesListLength"></a>

## getOpenTradesListLength(context) ⇒ <code>number</code>
EA SDK |
This function gets the length of the open trades list.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of the open trades list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |

<a name="getHistoryTradesListLength"></a>

## getHistoryTradesListLength(context) ⇒ <code>number</code>
EA SDK |
This function gets the length of the historical trades list.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of the historical trades list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |

<a name="getOpenTrade"></a>

## getOpenTrade(context, selector) ⇒ <code>object</code>
EA SDK |
This function gets the open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>object</code> - the open trade.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |
| selector | <code>number</code> | - the index of the open trade |

<a name="getBrokerName"></a>

## getBrokerName(orderOrTrade) ⇒ <code>string</code>
EA SDK |
This function gets the broker name of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the broker name.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getAccountId"></a>

## getAccountId(orderOrTrade) ⇒ <code>string</code>
EA SDK |
This function gets the account ID of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the account ID.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getTradeId"></a>

## getTradeId(trade) ⇒ <code>string</code>
EA SDK |
This function gets the trade ID of the specific open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the trade ID.  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific open trade or historical trade |

<a name="getSymbolName"></a>

## getSymbolName(orderOrTrade) ⇒ <code>string</code>
EA SDK |
This function gets the symbol name of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the symbol name.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getOpenPrice"></a>

## getOpenPrice(trade) ⇒ <code>number</code>
EA SDK |
This function gets the open price of the specific open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the open price.  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific open trade or historical trade |

<a name="getOpenTime"></a>

## getOpenTime(trade) ⇒ <code>number</code>
EA SDK |
This function gets the open time(UTC time stamp) of the specific open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the open time(UTC time stamp).  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific open trade or historical trade |

<a name="getOrderType"></a>

## getOrderType(orderOrTrade) ⇒ <code>number</code>
EA SDK |
This function gets the order type(buy or sell) of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the order type(ORDER_TYPE.OP_BUY or ORDER_TYPE.OP_SELL or ORDER_TYPE.OP_BUYLIMIT or ORDER_TYPE.OP_SELLLIMIT or ORDER_TYPE.OP_BUYSTOP or ORDER_TYPE.OP_SELLSTOP).  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getOpenLots"></a>

## getOpenLots(trade) ⇒ <code>number</code>
EA SDK |
This function gets the volume lots(or the bet per pip when it comes to Spread Betting) of the specific open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the volume lots(or the bet per pip when it comes to Spread Betting).  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific open trade or historical trade |

<a name="getTakeProfit"></a>

## getTakeProfit(orderOrTrade) ⇒ <code>number</code>
EA SDK |
This function gets the take profit of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the take profit.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getStopLoss"></a>

## getStopLoss(orderOrTrade) ⇒ <code>number</code>
EA SDK |
This function gets the stop loss of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the stop loss.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getUnrealizedPL"></a>

## getUnrealizedPL(openTrade) ⇒ <code>number</code>
EA SDK |
This function gets the unrealized profit or loss of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the unrealized profit or loss.  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | - the specific open trade |

<a name="getSwapPoint"></a>

## getSwapPoint(trade) ⇒ <code>number</code>
EA SDK |
This function gets the swap point of the specific open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the swap point.  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific open trade or historical trade |

<a name="getCommission"></a>

## getCommission(trade) ⇒ <code>number</code>
EA SDK |
This function gets the commission of the specific open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the commission.  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific open trade or historical trade |

<a name="getPL"></a>

## getPL(trade) ⇒ <code>number</code>
EA SDK |
This function gets the PL(profit or loss) of the specific historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the PL(profit or loss).  

| Param | Type | Description |
| --- | --- | --- |
| trade | <code>object</code> | - the specific historical trade |

<a name="getMagicNumber"></a>

## getMagicNumber(orderOrTrade) ⇒ <code>number</code>
EA SDK |
This function gets the magic number of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the magic number.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getComment"></a>

## getComment(orderOrTrade) ⇒ <code>number</code>
EA SDK |
This function gets the comment of the specific pending order or cancelled order or rejected order or open trade or historical trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the comment.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | - the specific pending order or cancelled order or rejected order or open trade or historical trade |

<a name="getQuotes"></a>

## getQuotes(context, brokerName, accountId, symbolName)
EA SDK |
This function declares the quotes of which symbol to get.
Phase (this API's scope): init

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the initFunction |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| symbolName | <code>string</code> | - the symbol name |

<a name="getBid"></a>

## getBid(context, brokerName, accountId, symbolName) ⇒ <code>number</code>
EA SDK |
This function gets the bid of the specific symbol.
Phase (this API's scope): onTick

**Kind**: global function  
**Returns**: <code>number</code> - -- the bid.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| symbolName | <code>string</code> | - the symbol name |

<a name="getAsk"></a>

## getAsk(context, brokerName, accountId, symbolName) ⇒ <code>number</code>
EA SDK |
This function gets the ask of the specific symbol.
Phase (this API's scope): onTick

**Kind**: global function  
**Returns**: <code>number</code> - the ask.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTickFunction |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| symbolName | <code>string</code> | - the symbol name |

<a name="getCurrentTick"></a>

## getCurrentTick(context) ⇒ <code>object</code>
EA SDK |
This function gets the current tick data that triggered the onTick event.
Phase (this API's scope): onTick

**Kind**: global function  
**Returns**: <code>object</code> - the current tick data.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTickFunction |

<a name="sendOrder"></a>

## sendOrder(brokerName, accountId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment, magicNumber, expiration)
EA SDK |
This function sends an order to the market.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| symbolName | <code>string</code> | - the symbol name |
| orderType | <code>number</code> | - the order type(ORDER_TYPE.OP_BUY or OP_SELL or OP_BUYLIMIT or OP_SELLLIMIT or OP_BUYSTOP or OP_SELLSTOP) |
| price | <code>number</code> | - the price(if the order is a market order, the price should be set by zero or the current bid or the current ask) |
| slippage | <code>number</code> | - the slippage |
| volume | <code>number</code> | - the lots(or the bet per pip when it comes to Spread Betting) |
| takeProfit | <code>number</code> | - the take profit |
| stopLoss | <code>number</code> | - the stop loss |
| comment | <code>string</code> | - the comment |
| magicNumber | <code>number</code> | - the magic number |
| expiration | <code>number</code> | - the expiration |

<a name="modifyOrder"></a>

## modifyOrder(brokerName, accountId, orderId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment, magicNumber, expiration)
EA SDK |
This function sends an order to the market to replace the specific order that the order ID refers to.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| orderId | <code>string</code> | - the order ID |
| symbolName | <code>string</code> | - the symbol name |
| orderType | <code>number</code> | - the order type(ORDER_TYPE.OP_BUY or OP_SELL or OP_BUYLIMIT or OP_SELLLIMIT or OP_BUYSTOP or OP_SELLSTOP) |
| price | <code>number</code> | - the price(if the order is a market order, the price should be set by zero or the current bid or the current ask) |
| slippage | <code>number</code> | - the slippage |
| volume | <code>number</code> | - the lots(or the bet per pip when it comes to Spread Betting) |
| takeProfit | <code>number</code> | - the take profit |
| stopLoss | <code>number</code> | - the stop loss |
| comment | <code>string</code> | - the comment |
| magicNumber | <code>number</code> | - the magic number |
| expiration | <code>number</code> | - the expiration |

<a name="cancelOrder"></a>

## cancelOrder(brokerName, accountId, orderId)
EA SDK |
This function cancels the specific pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| orderId | <code>string</code> | - the order ID |

<a name="modifyTpSlOfTrade"></a>

## modifyTpSlOfTrade(brokerName, accountId, tradeId, takeProfit, stopLoss)
EA SDK |
This function modifies the take profit or stop loss of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| tradeId | <code>string</code> | - the trade ID |
| takeProfit | <code>number</code> | - the take profit |
| stopLoss | <code>number</code> | - the stop loss |

<a name="closeTrade"></a>

## closeTrade(brokerName, accountId, tradeId, price, slippage)
EA SDK |
This function closes the specific open trade by sending a market order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| tradeId | <code>string</code> | - the trade ID |
| price | <code>number</code> | - the price(the price should be set by zero or the current bid or the current ask) |
| slippage | <code>number</code> | - the slippage |

<a name="getEAParameter"></a>

## getEAParameter(context, paramName) ⇒ <code>number</code> \| <code>string</code>
EA SDK |
This function gets parameter's value of EA.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> \| <code>string</code> - the value of the parameter.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |
| paramName | <code>string</code> | - the name of the parameter |

<a name="getChartHandle"></a>

## getChartHandle(context, brokerName, accountId, symbolName, timeFrame) ⇒ <code>number</code>
EA SDK |
This function gets the handle of the specific chart.
Phase (this API's scope): init

**Kind**: global function  
**Returns**: <code>number</code> - the handle.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the initFunction |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| symbolName | <code>string</code> | - the symbol name |
| timeFrame | <code>string</code> | - the time frame |

<a name="getIndicatorHandle"></a>

## getIndicatorHandle(context, brokerName, accountId, symbolName, timeFrame, indiName, params) ⇒ <code>number</code>
EA SDK |
This function gets the handle of the specific indicator.
Phase (this API's scope): init

**Kind**: global function  
**Returns**: <code>number</code> - the handle.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the initFunction |
| brokerName | <code>string</code> | - the broker name |
| accountId | <code>string</code> | - the account ID |
| symbolName | <code>string</code> | - the symbol name |
| timeFrame | <code>string</code> | - the time frame |
| indiName | <code>string</code> | - the name of indicator |
| params | <code>array</code> | - the parameters of indicator 	e.g. 	[{ 		name: "factor", 		value: 1 	}] |

<a name="getData"></a>

## getData(context, handle, name) ⇒ <code>array</code>
EA SDK |
This function gets the data of the specific handle.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>array</code> - the data.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the onTickFunction |
| handle | <code>number</code> | - the return value of the getChartHandle or the getIndicatorHandle |
| name | <code>string</code> | - the name of the specific data |

<a name="getAccountsListLength"></a>

## getAccountsListLength(context) ⇒ <code>number</code>
EA SDK |
This function gets the length of the list of the accounts that have been signed in.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of the accounts list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the initFunction or the deinitFunction or the onTickFunction |

<a name="getAccount"></a>

## getAccount(context, selector) ⇒ <code>object</code>
EA SDK |
This function gets the account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>object</code> - account.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | - the name should be the same as the name of the parameter of the initFunction or the deinitFunction or the onTickFunction |
| selector | <code>number</code> | - the index of the account |

<a name="getBrokerNameOfAccount"></a>

## getBrokerNameOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the broker name of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the broker name.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getAccountIdOfAccount"></a>

## getAccountIdOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the account ID of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the account ID.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getCurrencyOfAccount"></a>

## getCurrencyOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the currency name of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the currency name.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getToFixedOfAccount"></a>

## getToFixedOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the number to fixed-point of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the number to fixed-point.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getBalanceOfAccount"></a>

## getBalanceOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the balance of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the balance.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getPLOfAccount"></a>

## getPLOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the profit and loss statement of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the profit and loss statement.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getUnrealizedPLOfAccount"></a>

## getUnrealizedPLOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the unrealized profit and loss statement of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the unrealized profit and loss statement.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getEquityOfAccount"></a>

## getEquityOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the equity of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the equity.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getMarginUsedOfAccount"></a>

## getMarginUsedOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the margin used of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the margin used.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="getMarginAvailableOfAccount"></a>

## getMarginAvailableOfAccount(account) ⇒ <code>string</code>
EA SDK |
This function gets the margin available of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the margin available.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | - the specific account |

<a name="setOptimizationResult"></a>

## setOptimizationResult(context, result)
EA SDK |
This function sets the result for the optimization.
Phase (this API's scope): deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of parameter of deinitFunction |
| result | <code>number</code> | the result for the optimization |

<a name="getLatestTransBrokerName"></a>

## getLatestTransBrokerName(context) ⇒ <code>string</code>
EA SDK |
This function gets the broker name of the latest transaction that triggered the onTransaction event.
Phase (this API's scope): onTick | onTransaction | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the broker name of the latest transaction.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTransactionFunction |

<a name="getLatestTransAccountId"></a>

## getLatestTransAccountId(context) ⇒ <code>string</code>
EA SDK |
This function gets the account ID of the latest transaction that triggered the onTransaction event.
Phase (this API's scope): onTick | onTransaction | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the account ID of the latest transaction.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTransactionFunction |

<a name="getLatestTransId"></a>

## getLatestTransId(context) ⇒ <code>string</code>
EA SDK |
This function gets the ID of the latest transaction that triggered the onTransaction event.
Phase (this API's scope): onTick | onTransaction | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the ID of the latest transaction.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTransactionFunction |

<a name="getLatestTransType"></a>

## getLatestTransType(context) ⇒ <code>string</code>
EA SDK |
This function gets the type of the latest transaction that triggered the onTransaction event.
Phase (this API's scope): onTick | onTransaction | deinit

**Kind**: global function  
**Returns**: <code>string</code> - the type of the latest transaction.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTransactionFunction |

<a name="getLatestTrans"></a>

## getLatestTrans(context) ⇒ <code>object</code>
EA SDK |
This function gets the latest transaction that triggered the onTransaction event.
Phase (this API's scope): onTick | onTransaction | deinit

**Kind**: global function  
**Returns**: <code>object</code> - the latest transaction.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same as the name of the parameter of the onTransactionFunction |
