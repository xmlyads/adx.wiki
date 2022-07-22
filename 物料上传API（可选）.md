喜马拉雅支持图片、视频等物料存放在喜马拉雅平台侧。

通过物料上传API，DSP将物料在DSP侧的URL上传到喜马拉雅侧，喜马拉雅侧自动从URL中下载物料内容，并存放在喜马拉雅侧CDN上，API返回在喜马拉雅CDN上的URL。

**DSP在返回物料时直接返回喜马拉雅侧的物料地址。**

注意，物料上传API不是业界使用的物料审核API，在实时竞价阶段还需要返回物料的完整内容，目前尚不支持直接返回物料ID（不支持审核模式）。

### 请求地址
线上地址：https://adweb.ximalaya.com/ad-web/dsp/getXmlyImgUrl

### 接口请求方式
JSON<br>

请求头中必须带上Content-Type：application/json;charset=utf-8

### 请求参数说明

参数名称|参数类型|参数含义|备注
-------|-------|-------|----------------
dspUrls|Object[]|素材URL集合|一次处理最大素材个数：100
secret|String|dsp请求秘钥|dspId+ts+token进行MD5加密
dspId|Integer|dsp标识|
ts|Long|请求时间戳|  

dspUrls内容:

参数名称|参数类型|参数含义|备注
-------|-------|-------|--
imgId|String|素材的唯一标识|
imgUrl|String|素材URL|

**请求示例:**

```json
{
    "dspUrls":[
        {
            "imgId":"wewqeqweqe",
            "imgUrl":"http://www.baidu.com"
        },
        {
            "imgId":"213hqwe12",
            "imgUrl":"http://www.google.com"
        }
    ],
    "secret":"yiasdasheykh",
    "dspId":10001,
    "ts":156009890000
}
```

### 响应参数说明

参数名称|参数类型|参数含义|备注
-------|------|-------|----
code|Integer|返回状态码|
msg|String|返回状态说明|
data|Object|返回的数据内容|

data说明：

参数名称|参数类型|参数含义|备注
-------|-------|-------|--------------
acceptXmlyUrls|Object[]|喜马处理后URL集合|
rejectXmlyUrls|Object[]|喜马拒绝或者出错URL集合|

acceptXmlyUrls和rejectXmlyUrls说明:

参数名称|参数类型|参数含义|备注
-------|-------|-------|---------------
imgId|String|素材的唯一标识|对应请求参数的字段
imgXmlyUrl|String|喜马URL|

**响应示例**

```json
{
    "code":200,
    "msg":"SUCCESS",
    "data":{
        "acceptXmlyUrls":[
            {
                "imgId":"wewqeqweqe",
                "imgXmlyUrl":"http://www.ximalaya.com"
            }
        ],
        "rejectXmlyUrls":[
            {
                "imgId":"213hqwe12",
                "imgXmlyUrl":"http://www.google.com"
            }
        ]
    }
}
```

code码说明：

code码|code码说明|备注
------|---------|-----------------
200|请求成功|
400|参数不合法|eg：imgId must not be empty
405|非法请求|1、短时间内重复请求；2、秘钥验证不通过等。
500|请求处理失败|接口异常