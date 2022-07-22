喜马拉雅采用中广协CAID方案作为IDFA的设备标识补充，同时会将用户对IDFA的授权状态通过RTB协议告知DSP，DSP自己决定使用IDFA或CAID来识别用户。

**生效日期：** 喜马拉雅客户端3月中版本开始支持

具体新增字段如下：

字段名称|字段解释
-------|---------
idfalimit|iOS设备用户限制IDFA情况：<br>0:未确定，开发者尚未请求用户许可; <br> 1:受限制，用户开启了设备级别限制IDFA追踪; <br> 2: 被拒绝，弹窗后用户选择关闭IDFA授权，喜马自己生成了一个idfa；<br> 3.授权，可以继续获取IDFA <br> DSP可以简单地认为只有idfalimit=3时才会传递真正IDFA值<br>**目前该字段尚无意义，预计客户端4月底版本支持该字段**
caid|中广协iOS设备caid值，详情：http://www.china-caa.org/digital/caid/intro

详见RTB protobuf协议：[rtb_proto.proto](https://github.com/xmlyads/adx/blob/master/rtb_proto.proto)

![RTB协议更新字段](https://imagev2.xmcdn.com/storages/cd18-audiofreehighqps/CE/67/CMCoOSYECSjPAAHEYQCKU2DE.jpeg)

**宏替换支持：**

曝光、点击监测都支持CAID宏替换，CAID宏名称为：**\_\_CAID\_\_**