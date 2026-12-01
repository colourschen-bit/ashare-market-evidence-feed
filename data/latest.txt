# A股市场证据 · 独立数据出口

数据交易日：2026-12-01｜导出时间：2026-12-01T11:15:00.892Z｜同日有效：13/25

- exported_at仅为生成时间；每个指标以date为准。缺失不是0，旧值不参与同日联合确认。
- change_1/change_5仅在沪深300交易日历对应前1/5期有有效值时计算；单位见change_unit；海外/汇率仅作独立背景。
- ETF五期净申购看flow_5_sum，change_5是当日流量与五期前流量之差，两者不能混淆。
- ETF申赎与融资是局部代理，不能推导全A净流入、行业轮动或资金主体；超跌不等于见底。

|指标|值|单位|数据日期|状态|前1期变化|前5期变化|变化单位|ETF五期累计|
|---|---:|---|---|---|---:|---:|---|---:|
|指数收盘|4082.268|点|2026-12-01|same_date|-32.049|118.445|点|缺失|
|单日涨跌幅|-0.779|%|2026-12-01|same_date|-2.0404|-0.9186|百分点|缺失|
|20EMA乖离率|1.3025|%|2026-12-01|same_date|-0.9355|3.0451|百分点|缺失|
|ATR标准化偏离|0.77|倍|2026-12-01|same_date|-0.5686|1.9148|倍|缺失|
|沪深A股20日收盘新低家数|16|家|2026-12-01|same_date|-12|-1126|家|缺失|
|沪深A股低于20日均线比例|68.7717|%|2026-12-01|same_date|5.482|-21.0993|百分点|缺失|
|新低家数3日变化|-2223|家|2026-12-01|same_date|-1516.6667|-1695|家|缺失|
|融资余额|21720.6417|亿元|2026-11-30|stale|578.3026|301.4133|亿元|缺失|
|沪市融资净偿还额|-296.106|亿元|2026-11-30|stale|-244.9325|-314.4558|亿元|缺失|
|沪市融资净偿还强度|-2.6768|%|2026-11-30|stale|-2.2121|-2.8405|百分点|缺失|
|沪市融资压力3日变化|-1.1584|百分点|2026-11-30|stale|-0.9168|-1.4377|百分点|缺失|
|上涨股票比例|27.5126|%|2026-12-01|same_date|-61.3883|-7.483|百分点|缺失|
|上涨股票成交额占比|33.3602|%|2026-12-01|same_date|-55.251|-16.5869|百分点|缺失|
|300ETF每日份额变化|-19.737|亿份|2026-11-30|update_failed|-35.082|-23.76|亿份|缺失|
|固定4只宽基ETF净申购估算|-88.7374|亿元|2026-11-30|update_failed|-215.5117|-165.4316|亿元|198.6167|
|银银间7天回购利率|1.3801|%|2026-12-01|same_date|-0.0461|-0.0176|百分点|缺失|
|DR001相对隔夜政策利率|3.08|bp|2026-12-01|same_date|-3|0.69|bp|缺失|
|信用利差|48.06|bp|2026-12-01|same_date|-1.75|8.41|bp|缺失|
|美元兑离岸人民币|6.6523|CNH/美元|2026-11-30|background_only|-0.0421|-0.2115|%|缺失|
|沪深300滚动市盈率|13.37|倍|2026-11-30|update_failed|0.1|0.35|倍|缺失|
|盈利上修净比例（预测EPS代理）|-30.5164|百分点|2026-12-01|same_date|缺失|7.5788|百分点|缺失|
|沪深300ETF 30日平值IV估算|21.0104|%|2026-11-03|stale|缺失|缺失|百分点|缺失|
|本地IV30 / IV90估算|1.023|倍|2026-11-03|stale|缺失|缺失|倍|缺失|
|沪深300ETF认沽认购成交比|0.5303|倍|2026-11-30|stale|-0.0134|-0.2077|倍|缺失|
|美国VIX收盘|21.96||2026-11-30|background_only|-1.85|-4.66||缺失|

状态：same_date=与指数记录同日且有效；stale=日期滞后；missing=缺失；update_failed=最近更新失败；manual_unverified=手工待核；background_only=海外/汇率背景。
前1/5期的起始日期、来源、指标定义及限制见同目录latest.json；同日有效仅相对market_date，不保证是今天。

- close：新浪财经日线；https://quotes.sina.cn/cn/api/json_v2.php/CN_MarketDataService.getKLineData?symbol=sh000300&scale=240&ma=no&datalen=800
- return_1d：新浪财经日线；https://quotes.sina.cn/cn/api/json_v2.php/CN_MarketDataService.getKLineData?symbol=sh000300&scale=240&ma=no&datalen=800
- ema20_gap：新浪财经日线；https://quotes.sina.cn/cn/api/json_v2.php/CN_MarketDataService.getKLineData?symbol=sh000300&scale=240&ma=no&datalen=800
- atr_gap：新浪财经日线；https://quotes.sina.cn/cn/api/json_v2.php/CN_MarketDataService.getKLineData?symbol=sh000300&scale=240&ma=no&datalen=800
- new_low20_count：腾讯前复权日线·自行统计；https://gu.qq.com/
- below_ma20_pct：腾讯前复权日线·SMA20广度；https://gu.qq.com/
- new_low3_change：腾讯日线·新低扩散变化；https://gu.qq.com/
- margin_balance：东方财富融资账户统计；https://datacenter-web.eastmoney.com/api/data/v1/get?reportName=RPTA_WEB_MARGIN_DAILYTRADE&columns=ALL&pageNumber=1&pageSize=250&sortColumns=STATISTICS_DATE&sortTypes=-1
- margin_net_repay：上海证券交易所；https://query.sse.com.cn/marketdata/tradedata/queryMargin.do?isPagination=true&beginDate=20251126&endDate=20261201&tabType=&stockCode=&pageHelp.pageSize=5000&pageHelp.pageNo=1&pageHelp.beginPage=1&pageHelp.cacheSize=1&pageHelp.endPage=5
- margin_pressure：上海证券交易所·计算；https://query.sse.com.cn/marketdata/tradedata/queryMargin.do?isPagination=true&beginDate=20251126&endDate=20261201&tabType=&stockCode=&pageHelp.pageSize=5000&pageHelp.pageNo=1&pageHelp.beginPage=1&pageHelp.cacheSize=1&pageHelp.endPage=5
- margin_pressure_change：上交所·沪市压力变化；https://query.sse.com.cn/marketdata/tradedata/queryMargin.do?isPagination=true&beginDate=20251126&endDate=20261201&tabType=&stockCode=&pageHelp.pageSize=5000&pageHelp.pageNo=1&pageHelp.beginPage=1&pageHelp.cacheSize=1&pageHelp.endPage=5
- advancers_pct：新浪全A行情·计算；https://finance.sina.com.cn/stock/
- up_amount_pct：新浪全A行情·计算；https://finance.sina.com.cn/stock/
- etf300_share_change：上海证券交易所ETF规模；https://query.sse.com.cn/commonQuery.do?isPagination=true&pageHelp.pageSize=10000&pageHelp.pageNo=1&pageHelp.beginPage=1&pageHelp.cacheSize=1&pageHelp.endPage=1&sqlId=COMMON_SSE_ZQPZ_ETFZL_XXPL_ETFGM_SEARCH_L&STAT_DATE=2026-11-30
- etf_creation：沪深交易所份额 / 东方财富单位净值·估算；https://www.sse.com.cn/market/funddata/volumn/etfvolumn/
- dr007：中国货币网·DR007加权利率；https://www.chinamoney.com.cn/r/cms/www/chinamoney/data/currency/prr-md.json
- funding_spread_on：中国货币网 / 人民银行·计算；https://www.pbc.gov.cn/zhengcehuobisi/125207/125213/125431/125475/2026120108501543972/index.html
- credit_spread：中债估值·同日同期限计算；https://yield.chinabond.com.cn/cbweb-pbc-web/pbc/historyQuery?startDate=2026-06-04&endDate=2026-12-01&gjqx=0&qxId=ycqx&locale=cn_ZH
- usdcnh：新浪财经·USD/CNH日线；https://vip.stock.finance.sina.com.cn/forex/api/jsonp.php/var%20_fx=/NewForexService.getDayKLine?symbol=fx_susdcnh
- pe_ttm：中证指数；https://www.csindex.com.cn/csindex-home/perf/index-perf?indexCode=000300&startDate=20230705&endDate=20261130
- earnings_revision：东方财富预测EPS快照·计算；https://data.eastmoney.com/report/profitforecast.html
- local_iv30：上交所合约 / 新浪报价·平值IV估算；https://www.sse.com.cn/assortment/options/risk/
- iv_term：上交所合约 / 新浪报价·期限结构估算；https://www.sse.com.cn/assortment/options/risk/
- put_call：上交所510300期权；https://query.sse.com.cn/commonQuery.do?isPagination=false&sqlId=COMMON_SSE_ZQPZ_YSP_QQ_SJTJ_MRTJ_CX&tradeDate=20261130
- vix：CBOE；https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv
