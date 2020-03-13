## Functions

<dl>
<dt><a href="#popupMessage">popupMessage(message)</a></dt>
<dd><p>Common Function SDK
This function pops up message.</p>
</dd>
<dt><a href="#popupWarningMessage">popupWarningMessage(warning)</a></dt>
<dd><p>Common Function SDK
This function pops up warning message.</p>
</dd>
<dt><a href="#popupErrorMessage">popupErrorMessage(error)</a></dt>
<dd><p>Common Function SDK
This function pops up error message.</p>
</dd>
<dt><a href="#printMessage">printMessage(message)</a></dt>
<dd><p>Common Function SDK
This function prints message.</p>
</dd>
<dt><a href="#printWarningMessage">printWarningMessage(warning)</a></dt>
<dd><p>Common Function SDK
This function prints warning message.</p>
</dd>
<dt><a href="#printErrorMessage">printErrorMessage(error)</a></dt>
<dd><p>Common Function SDK
This function prints error message.</p>
</dd>
<dt><a href="#registerIndicator">registerIndicator(indiName, indiDesc, indicatorFunction, paramsTemplate, extParamDataInputTmpl, extParamDataOutputTmpl, whereToRenderTmpl)</a></dt>
<dd><p>Indicator SDK
This function registers indicator.</p>
</dd>
<dt><a href="#setIndiShift">setIndiShift(context, name, shift)</a></dt>
<dd><p>Indicator SDK
This function sets the shift value of the data output of indicator.</p>
</dd>
<dt><a href="#getIndiParameter">getIndiParameter(context, paramName)</a> ⇒ <code>number</code> | <code>string</code></dt>
<dd><p>Indicator SDK
This function gets parameter&#39;s value of indicator.</p>
</dd>
<dt><a href="#getDataInput">getDataInput(context, index)</a> ⇒ <code>array</code></dt>
<dd><p>Indicator SDK
This function gets data input.</p>
</dd>
<dt><a href="#getDataOutput">getDataOutput(context, name)</a> ⇒ <code>array</code></dt>
<dd><p>Indicator SDK
This function gets data output.</p>
</dd>
<dt><a href="#getCalculatedLength">getCalculatedLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>Indicator SDK
This function gets the length of data calculated.</p>
</dd>
<dt><a href="#registerEA">registerEA(eaName, eaDesc, paramsTemplate, initFunction, deinitFunction, onTickFunction)</a></dt>
<dd><p>EA SDK
This function registers EA.</p>
</dd>
<dt><a href="#getPendingOrdersListLength">getPendingOrdersListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the length of pending orders list.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPendingOrder">getPendingOrder(context, selector)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK
This function gets pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOrderId">getOrderId(pendingOrder)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the order ID of the specific pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPrice">getPrice(pendingOrder)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the price of the specific pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getTime">getTime(pendingOrder)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the time(UTC time stamp) of the specific pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getLots">getLots(pendingOrder)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the volume lots(100000 units per lot) of the specific pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenTradesListLength">getOpenTradesListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the length of open trades list.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenTrade">getOpenTrade(context, selector)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK
This function gets open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getBrokerName">getBrokerName(orderOrTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the broker name of the specific pending order or open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getAccountId">getAccountId(orderOrTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the account ID of the specific pending order or open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getTradeId">getTradeId(openTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the trade ID of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getSymbolName">getSymbolName(orderOrTrade)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the symbol name of the specific pending order or open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenPrice">getOpenPrice(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the open price of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenTime">getOpenTime(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the open time(UTC time stamp) of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOrderType">getOrderType(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the order type(buy or sell) of the specific pending order or open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getOpenLots">getOpenLots(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the volume lots(100000 units per lot) of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getTakeProfit">getTakeProfit(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the take profit of the specific pending order or open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getStopLoss">getStopLoss(orderOrTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the stop loss of the specific pending order or open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getUnrealizedPL">getUnrealizedPL(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the unrealized profit or loss of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getSwapPoint">getSwapPoint(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the swap point of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getCommission">getCommission(openTrade)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the commission of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getQuotes">getQuotes(context, brokerName, accountId, symbolName)</a></dt>
<dd><p>EA SDK
This function declares the quotes of which symbol to get.
Phase (this API&#39;s scope): init</p>
</dd>
<dt><a href="#getBid">getBid(context, brokerName, accountId, symbolName)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the bid of the specific symbol.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getAsk">getAsk(context, brokerName, accountId, symbolName)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the ask of the specific symbol.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#sendOrder">sendOrder(brokerName, accountId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment)</a></dt>
<dd><p>EA SDK
This function sends order to market.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#modifyOrder">modifyOrder(brokerName, accountId, orderId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment)</a></dt>
<dd><p>EA SDK
This function sends order to market.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#cancelOrder">cancelOrder(brokerName, accountId, orderId)</a></dt>
<dd><p>EA SDK
This function cancels the specific pending order.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#modifyTpSlOfTrade">modifyTpSlOfTrade(brokerName, accountId, tradeId, takeProfit, stopLoss)</a></dt>
<dd><p>EA SDK
This function modifies the take profit or stop loss of the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#closeTrade">closeTrade(brokerName, accountId, tradeId)</a></dt>
<dd><p>EA SDK
This function closes the specific open trade.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getEAParameter">getEAParameter(context, paramName)</a> ⇒ <code>number</code> | <code>string</code></dt>
<dd><p>EA SDK
This function gets parameter&#39;s value of EA.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getChartHandle">getChartHandle(context, brokerName, accountId, symbolName, timeFrame)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the handle of the specific chart.
Phase (this API&#39;s scope): init</p>
</dd>
<dt><a href="#getIndicatorHandle">getIndicatorHandle(context, brokerName, accountId, symbolName, timeFrame, indiName, params)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the handle of the specific indicator.
Phase (this API&#39;s scope): init</p>
</dd>
<dt><a href="#getData">getData(context, handle, name)</a> ⇒ <code>array</code></dt>
<dd><p>EA SDK
This function gets the data of the specific handle.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getAccountsListLength">getAccountsListLength(context)</a> ⇒ <code>number</code></dt>
<dd><p>EA SDK
This function gets the length of the list of the accounts that have been signed in.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getAccount">getAccount(context, selector)</a> ⇒ <code>object</code></dt>
<dd><p>EA SDK
This function gets account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getBrokerNameOfAccount">getBrokerNameOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the broker name of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getAccountIdOfAccount">getAccountIdOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the account ID of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getCurrencyOfAccount">getCurrencyOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the currency name of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getToFixedOfAccount">getToFixedOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the tofixed of the specific account.
Phase (this API&#39;s scope): init | onTick | deinit</p>
</dd>
<dt><a href="#getBalanceOfAccount">getBalanceOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the balance of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getPLOfAccount">getPLOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the profit and loss statement of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getEquityOfAccount">getEquityOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the equity of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getMarginUsedOfAccount">getMarginUsedOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the margin used of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#getMarginAvailableOfAccount">getMarginAvailableOfAccount(account)</a> ⇒ <code>string</code></dt>
<dd><p>EA SDK
This function gets the margin available of the specific account.
Phase (this API&#39;s scope): onTick | deinit</p>
</dd>
<dt><a href="#setOptimizationResult">setOptimizationResult(context, result)</a></dt>
<dd><p>EA SDK
This function sets the result for the optimization.
Phase (this API&#39;s scope): deinit</p>
</dd>
</dl>

<a name="popupMessage"></a>

## popupMessage(message)
Common Function SDK
This function pops up message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> | 

<a name="popupWarningMessage"></a>

## popupWarningMessage(warning)
Common Function SDK
This function pops up warning message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| warning | <code>string</code> | message |

<a name="popupErrorMessage"></a>

## popupErrorMessage(error)
Common Function SDK
This function pops up error message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>string</code> | message |

<a name="printMessage"></a>

## printMessage(message)
Common Function SDK
This function prints message.

**Kind**: global function  

| Param | Type |
| --- | --- |
| message | <code>string</code> | 

<a name="printWarningMessage"></a>

## printWarningMessage(warning)
Common Function SDK
This function prints warning message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| warning | <code>string</code> | message |

<a name="printErrorMessage"></a>

## printErrorMessage(error)
Common Function SDK
This function prints error message.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>string</code> | message |

<a name="registerIndicator"></a>

## registerIndicator(indiName, indiDesc, indicatorFunction, paramsTemplate, extParamDataInputTmpl, extParamDataOutputTmpl, whereToRenderTmpl)
Indicator SDK
This function registers indicator.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| indiName | <code>string</code> | name of indicator |
| indiDesc | <code>string</code> | description of indicator |
| indicatorFunction | <code>function</code> | function of indicator (e.g. function (context) {}) |
| paramsTemplate | <code>array</code> | parameters of indicator (the range MUST be filled with null if the type is NOT PARAMETER.NUMBER) 	e.g. 	[{ 		name: "factor", 		value: 1, 		required: true, 		type: PARAMETER.NUMBER, 		range: [0, 1] 	}, 	{ 		name: "checked", 		value: true, 		required: false, 		type: PARAMETER.BOOLEAN, 		range: null 	}] |
| extParamDataInputTmpl | <code>array</code> | maps of the data input of indicator and index 	e.g. 	[{ 		name: DATA_NAME.CLOSE, 		index: 1 	}] |
| extParamDataOutputTmpl | <code>array</code> | setting for the output of indicator 	e.g. 	[{ 		name: "x", 		visible: true, 		renderType: RENDER_TYPE.LINE, 		color: "steelblue" 	}] |
| whereToRenderTmpl | <code>number</code> | WHERE_TO_RENDER.CHART_WINDOW or WHERE_TO_RENDER.SEPARATE_WINDOW |

<a name="setIndiShift"></a>

## setIndiShift(context, name, shift)
Indicator SDK
This function sets the shift value of the data output of indicator.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of indicatorFunction |
| name | <code>string</code> | specifies the name of the data output of indicator |
| shift | <code>string</code> | specifies the shift value of the data output of indicator |

<a name="getIndiParameter"></a>

## getIndiParameter(context, paramName) ⇒ <code>number</code> \| <code>string</code>
Indicator SDK
This function gets parameter's value of indicator.

**Kind**: global function  
**Returns**: <code>number</code> \| <code>string</code> - the value of parameter.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of indicatorFunction |
| paramName | <code>string</code> | the name of parameter |

<a name="getDataInput"></a>

## getDataInput(context, index) ⇒ <code>array</code>
Indicator SDK
This function gets data input.

**Kind**: global function  
**Returns**: <code>array</code> - data input of indicator.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of indicatorFunction |
| index | <code>number</code> | specifies the index of the data input of indicator |

<a name="getDataOutput"></a>

## getDataOutput(context, name) ⇒ <code>array</code>
Indicator SDK
This function gets data output.

**Kind**: global function  
**Returns**: <code>array</code> - data output of indicator.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of indicatorFunction |
| name | <code>string</code> | specifies the name of the data output of indicator |

<a name="getCalculatedLength"></a>

## getCalculatedLength(context) ⇒ <code>number</code>
Indicator SDK
This function gets the length of data calculated.

**Kind**: global function  
**Returns**: <code>number</code> - the length of data calculated.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of indicatorFunction |

<a name="registerEA"></a>

## registerEA(eaName, eaDesc, paramsTemplate, initFunction, deinitFunction, onTickFunction)
EA SDK
This function registers EA.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| eaName | <code>string</code> | name of EA |
| eaDesc | <code>string</code> | description of EA |
| paramsTemplate | <code>array</code> | parameters of EA (the range MUST be filled with null if the type is NOT PARAMETER.NUMBER) 	e.g. 	[{ 		name: "factor", 		value: 1, 		required: true, 		type: PARAMETER.NUMBER, 		range: [0, 1] 	}, 	{ 		name: "checked", 		value: true, 		required: false, 		type: PARAMETER.BOOLEAN, 		range: null 	}] |
| initFunction | <code>function</code> | init function of EA (e.g. function () {}) |
| deinitFunction | <code>function</code> | deinit function of EA (e.g. function () {}) |
| onTickFunction | <code>function</code> | onTick function of EA (e.g. function (context) {}) |

<a name="getPendingOrdersListLength"></a>

## getPendingOrdersListLength(context) ⇒ <code>number</code>
EA SDK
This function gets the length of pending orders list.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of pending orders list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |

<a name="getPendingOrder"></a>

## getPendingOrder(context, selector) ⇒ <code>object</code>
EA SDK
This function gets pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>object</code> - pending order.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| selector | <code>number</code> | index of pending order |

<a name="getOrderId"></a>

## getOrderId(pendingOrder) ⇒ <code>string</code>
EA SDK
This function gets the order ID of the specific pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - order ID.  

| Param | Type | Description |
| --- | --- | --- |
| pendingOrder | <code>object</code> | specific pending order |

<a name="getPrice"></a>

## getPrice(pendingOrder) ⇒ <code>number</code>
EA SDK
This function gets the price of the specific pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - price.  

| Param | Type | Description |
| --- | --- | --- |
| pendingOrder | <code>object</code> | specific pending order |

<a name="getTime"></a>

## getTime(pendingOrder) ⇒ <code>number</code>
EA SDK
This function gets the time(UTC time stamp) of the specific pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - time(UTC time stamp).  

| Param | Type | Description |
| --- | --- | --- |
| pendingOrder | <code>object</code> | specific pending order |

<a name="getLots"></a>

## getLots(pendingOrder) ⇒ <code>number</code>
EA SDK
This function gets the volume lots(100000 units per lot) of the specific pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - volume lots(100000 units per lot).  

| Param | Type | Description |
| --- | --- | --- |
| pendingOrder | <code>object</code> | specific pending order |

<a name="getOpenTradesListLength"></a>

## getOpenTradesListLength(context) ⇒ <code>number</code>
EA SDK
This function gets the length of open trades list.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of open trades list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |

<a name="getOpenTrade"></a>

## getOpenTrade(context, selector) ⇒ <code>object</code>
EA SDK
This function gets open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>object</code> - open trade.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| selector | <code>number</code> | index of open trade |

<a name="getBrokerName"></a>

## getBrokerName(orderOrTrade) ⇒ <code>string</code>
EA SDK
This function gets the broker name of the specific pending order or open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - broker name.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | specific pending order or open trade |

<a name="getAccountId"></a>

## getAccountId(orderOrTrade) ⇒ <code>string</code>
EA SDK
This function gets the account ID of the specific pending order or open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - account ID.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | specific pending order or open trade |

<a name="getTradeId"></a>

## getTradeId(openTrade) ⇒ <code>string</code>
EA SDK
This function gets the trade ID of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - trade ID.  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getSymbolName"></a>

## getSymbolName(orderOrTrade) ⇒ <code>string</code>
EA SDK
This function gets the symbol name of the specific pending order or open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - symbol name.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | specific pending order or open trade |

<a name="getOpenPrice"></a>

## getOpenPrice(openTrade) ⇒ <code>number</code>
EA SDK
This function gets the open price of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - open price.  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getOpenTime"></a>

## getOpenTime(openTrade) ⇒ <code>number</code>
EA SDK
This function gets the open time(UTC time stamp) of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - open time(UTC time stamp).  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getOrderType"></a>

## getOrderType(orderOrTrade) ⇒ <code>number</code>
EA SDK
This function gets the order type(buy or sell) of the specific pending order or open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - order type(ORDER_TYPE.OP_BUY or ORDER_TYPE.OP_SELL).  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | specific pending order or open trade |

<a name="getOpenLots"></a>

## getOpenLots(openTrade) ⇒ <code>number</code>
EA SDK
This function gets the volume lots(100000 units per lot) of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - volume lots(100000 units per lot).  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getTakeProfit"></a>

## getTakeProfit(orderOrTrade) ⇒ <code>number</code>
EA SDK
This function gets the take profit of the specific pending order or open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - take profit.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | specific pending order or open trade |

<a name="getStopLoss"></a>

## getStopLoss(orderOrTrade) ⇒ <code>number</code>
EA SDK
This function gets the stop loss of the specific pending order or open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - stop loss.  

| Param | Type | Description |
| --- | --- | --- |
| orderOrTrade | <code>object</code> | specific pending order or open trade |

<a name="getUnrealizedPL"></a>

## getUnrealizedPL(openTrade) ⇒ <code>number</code>
EA SDK
This function gets the unrealized profit or loss of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - unrealized profit or loss.  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getSwapPoint"></a>

## getSwapPoint(openTrade) ⇒ <code>number</code>
EA SDK
This function gets the swap point of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - swap point.  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getCommission"></a>

## getCommission(openTrade) ⇒ <code>number</code>
EA SDK
This function gets the commission of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - commission.  

| Param | Type | Description |
| --- | --- | --- |
| openTrade | <code>object</code> | specific open trade |

<a name="getQuotes"></a>

## getQuotes(context, brokerName, accountId, symbolName)
EA SDK
This function declares the quotes of which symbol to get.
Phase (this API's scope): init

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| symbolName | <code>string</code> | symbol name |

<a name="getBid"></a>

## getBid(context, brokerName, accountId, symbolName) ⇒ <code>number</code>
EA SDK
This function gets the bid of the specific symbol.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - bid.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| symbolName | <code>string</code> | symbol name |

<a name="getAsk"></a>

## getAsk(context, brokerName, accountId, symbolName) ⇒ <code>number</code>
EA SDK
This function gets the ask of the specific symbol.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - ask.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| symbolName | <code>string</code> | symbol name |

<a name="sendOrder"></a>

## sendOrder(brokerName, accountId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment)
EA SDK
This function sends order to market.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| symbolName | <code>string</code> | symbol name |
| orderType | <code>number</code> | order type(ORDER_TYPE.OP_BUY or OP_SELL or OP_BUYLIMIT or OP_SELLLIMIT or OP_BUYSTOP or OP_SELLSTOP) |
| price | <code>number</code> | price(if the order is market order, price should be set by zero) |
| slippage | <code>number</code> | always be 0(in this version, the trade will be opened by market price) |
| volume | <code>number</code> | lots(100000 units per lot) |
| takeProfit | <code>number</code> | take profit |
| stopLoss | <code>number</code> | stop loss |
| comment | <code>string</code> |  |

<a name="modifyOrder"></a>

## modifyOrder(brokerName, accountId, orderId, symbolName, orderType, price, slippage, volume, takeProfit, stopLoss, comment)
EA SDK
This function sends order to market.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| orderId | <code>string</code> | order ID |
| symbolName | <code>string</code> | symbol name |
| orderType | <code>number</code> | order type(ORDER_TYPE.OP_BUY or OP_SELL or OP_BUYLIMIT or OP_SELLLIMIT or OP_BUYSTOP or OP_SELLSTOP) |
| price | <code>number</code> | price(if the order is market order, price should be set by zero) |
| slippage | <code>number</code> | always be 0(in this version, the trade will be opened by market price) |
| volume | <code>number</code> | lots(100000 units per lot) |
| takeProfit | <code>number</code> | take profit |
| stopLoss | <code>number</code> | stop loss |
| comment | <code>string</code> |  |

<a name="cancelOrder"></a>

## cancelOrder(brokerName, accountId, orderId)
EA SDK
This function cancels the specific pending order.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| orderId | <code>string</code> | order ID |

<a name="modifyTpSlOfTrade"></a>

## modifyTpSlOfTrade(brokerName, accountId, tradeId, takeProfit, stopLoss)
EA SDK
This function modifies the take profit or stop loss of the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| tradeId | <code>string</code> | trade ID |
| takeProfit | <code>number</code> | take profit |
| stopLoss | <code>number</code> | stop loss |

<a name="closeTrade"></a>

## closeTrade(brokerName, accountId, tradeId)
EA SDK
This function closes the specific open trade.
Phase (this API's scope): onTick | deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| tradeId | <code>string</code> | trade ID |

<a name="getEAParameter"></a>

## getEAParameter(context, paramName) ⇒ <code>number</code> \| <code>string</code>
EA SDK
This function gets parameter's value of EA.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> \| <code>string</code> - the value of parameter.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| paramName | <code>string</code> | the name of parameter |

<a name="getChartHandle"></a>

## getChartHandle(context, brokerName, accountId, symbolName, timeFrame) ⇒ <code>number</code>
EA SDK
This function gets the handle of the specific chart.
Phase (this API's scope): init

**Kind**: global function  
**Returns**: <code>number</code> - handle.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| symbolName | <code>string</code> | symbol name |
| timeFrame | <code>string</code> | time frame |

<a name="getIndicatorHandle"></a>

## getIndicatorHandle(context, brokerName, accountId, symbolName, timeFrame, indiName, params) ⇒ <code>number</code>
EA SDK
This function gets the handle of the specific indicator.
Phase (this API's scope): init

**Kind**: global function  
**Returns**: <code>number</code> - handle.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| brokerName | <code>string</code> | broker name |
| accountId | <code>string</code> | account ID |
| symbolName | <code>string</code> | symbol name |
| timeFrame | <code>string</code> | time frame |
| indiName | <code>string</code> | name of indicator |
| params | <code>array</code> | parameters of indicator 	e.g. 	[{ 		name: "factor", 		value: 1 	}] |

<a name="getData"></a>

## getData(context, handle, name) ⇒ <code>array</code>
EA SDK
This function gets the data of the specific handle.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>array</code> - data.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of onTickFunction |
| handle | <code>number</code> | the return value of getChartHandle or getIndicatorHandle |
| name | <code>string</code> | name of the specific data |

<a name="getAccountsListLength"></a>

## getAccountsListLength(context) ⇒ <code>number</code>
EA SDK
This function gets the length of the list of the accounts that have been signed in.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>number</code> - the length of accounts list.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of initFunction or deinitFunction or onTickFunction |

<a name="getAccount"></a>

## getAccount(context, selector) ⇒ <code>object</code>
EA SDK
This function gets account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>object</code> - account.  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of initFunction or deinitFunction or onTickFunction |
| selector | <code>number</code> | index of account |

<a name="getBrokerNameOfAccount"></a>

## getBrokerNameOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the broker name of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - broker name.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getAccountIdOfAccount"></a>

## getAccountIdOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the account ID of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - account ID.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getCurrencyOfAccount"></a>

## getCurrencyOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the currency name of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - currency name.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getToFixedOfAccount"></a>

## getToFixedOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the tofixed of the specific account.
Phase (this API's scope): init | onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - tofixed to round numbers.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getBalanceOfAccount"></a>

## getBalanceOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the balance of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - balance.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getPLOfAccount"></a>

## getPLOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the profit and loss statement of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - profit and loss statement.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getEquityOfAccount"></a>

## getEquityOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the equity of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - equity.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getMarginUsedOfAccount"></a>

## getMarginUsedOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the margin used of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - margin used.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="getMarginAvailableOfAccount"></a>

## getMarginAvailableOfAccount(account) ⇒ <code>string</code>
EA SDK
This function gets the margin available of the specific account.
Phase (this API's scope): onTick | deinit

**Kind**: global function  
**Returns**: <code>string</code> - margin available.  

| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | specific account |

<a name="setOptimizationResult"></a>

## setOptimizationResult(context, result)
EA SDK
This function sets the result for the optimization.
Phase (this API's scope): deinit

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>object</code> | the name should be the same with the name of parameter of deinitFunction |
| result | <code>number</code> | the result for the optimization |

