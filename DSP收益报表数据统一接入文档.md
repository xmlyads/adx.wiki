DSP方需推送日收益数据至喜马拉雅媒体侧
### 请求地址
测试环境： http://adx.test.ximalaya.com/ad-exchange-external-web/ report/pushReportData

线上环境： http://adx.ximalaya.com/  ad-exchange-external-web/ report/pushReportData
### 请求方式
POST 请求，请求头中携带：Content-Type：application/json，token（生成方式见附录一）
### 请求参数说明
参数名称|参数类型|是否必填|说明
-------|-------|-------|----------------
 dspId   | int   | 是   | DSP唯一标识
 reportDatas   | ReportData[]   | 是   | 报表数据内容，最多 300 条 

ReportData 内容如下：

参数名称|参数类型|是否必填|说明
-------|-------|-------|----------------
| appId   | String   | 是   | DSP 方应用 ID   | 
| appName   | String   | 否   | DSP 方应用名称   | 
| dspPositionId   | String   | 是   | DSP 方广告位 ID   | 
| dspPositionName   | String   | 是   | DSP 方广告位名称   | 
| positionId   | int   | 是   | 喜马方广告位 ID   | 
| styleId   | int   | 是   | 喜马方样式 ID   | 
| dealId   | long   | 否（建议填写）   | deal 信息唯一 ID   | 
| statDate   | String   | 是   | 数据日期，格式：2020-01-01   | 
| requestNum   | long   | 是   | 请求数   | 
| responseNum   | long   | 是   | 下发数   | 
| showNum   | long   | 是   | 曝光数   | 
| clickNum   | long   | 是   | 点击数   | 
| fillRate   | String   | 否   | 填充率   | 
| clickRate   | String   | 否   | 点击率   | 
| ecpm   | double   | 是   | ecpm，单位：元   | 
| revenue   | double   | 是   | 收入，单位：元   | 
### 响应字段说明
字段名称|字段类型|是否必填|说明
-------|-------|-------|----------------
| code   | int   | 是   | 返回码，0：推送正常   | 
| msg   | String   | 是   | 返回信息   | 
### 附录一
token 生成规则如下：

token = base64(dspId + time + sign)，参数之间使用逗号隔开。

time：为当前时间戳（精确到秒），这个值会和接收到请求时的服务器时间戳值偏差（正负），超过 1800 秒（30 分钟）时，请求会被忽略。需要重新生成 token。

sign 生成规则如下：

sign = md5(dspId + secret + time)。

其中，dspId 和 secret 是 token 生成的重要信息，由喜马拉雅侧提供。
### 附录二
返回码|说明
-------|----------------
| 0   | 数据推送正常   | 
| 100   |  缺少必要的参数   | 
| 300   | 无效的 token   | 
| 301   | 请求时间戳不合法   | 
| 400   | 请求限流|
| 900   | 请求方式错误|
| 1000   | 系统内部未知异常   | 
### 附录三
线上每半个小时只允许推送一次数据
### 附录四
请求参数示例：

`{
	"dspId":11111,
	"reportDatas":[
		{
			"appId":"123456",
			"appName":"喜马拉雅—ANDROID",
			"dspPositionId":"312314144141",
			"dspPositionName":"开屏",
			"positionId":1,
			"styleId":4,
			"statDate":"2020-06-13",
			"requestNum":1000,
			"responseNum":600,
			"showNum":500,
			"clickNum":300,
			"ecpm":10.1,
			"revenue":5050.0
		}
	]
}`

响应示例：

`{
    "code": 0,
    "msg": "OK"
}`
