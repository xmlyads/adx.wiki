## 背景
为了提升DSP推广转化效果，在合规的前提下，优化APP唤起/APP下载/小程序调起的成功率，定制此协议要求。
## 推广目标回传要求
要求DSP在响应中回传[BidResponse.SeatBid.Bid](https://github.com/xmlyads/adx/blob/master/rtb_proto.proto#L131)结构下的字段：
```protobuf
int32 clicktype = 12;  // 点击类型：对应BidRequest中的clicktype（ 0：默认跳转落地页；1：不能跳转；2：app唤醒；3：app下载；4：拨打电话；5：跳转小程序）
```
## APP唤醒要求
* BidResponse.SeatBid.Bid中的clicktype=2
* 要求DSP在响应中回传[BidResponse.SeatBid.Bid.AppInfo](https://github.com/xmlyads/adx/blob/master/rtb_proto.proto#L175)结构下的字段：
```protobuf
string dplink = 1;                  // [APP唤醒]唤起APP Scheme，iOS Universal Links也填充到该字段中
string appname = 2;                 // [APP下载][APP唤醒]APP名称
string pkgname = 3;                 // [APP下载][APP唤醒]APP pkgname
string evokemonitorurl = 4;         // [APP唤醒]唤起APP成功检测地址 - DSP监测调起率使用
string evokefailmonitorurl = 5;     // [APP唤醒]唤起APP失败检测地址 - DSP监测调起率使用
```
其中，**dplink/pkgname必传**，其余字段建议回传<br>
按要求传递APP唤醒相关参数后，喜马拉雅可以针对DP做一系列优化以提升调起率。
## APP下载要求
* BidResponse.SeatBid.Bid中的clicktype=3
* 要求DSP在响应中回传[BidResponse.SeatBid.Bid.AppInfo](https://github.com/xmlyads/adx/blob/master/rtb_proto.proto#L175)结构下的字段：
```protobuf
string appname = 2;                 // [APP下载][APP唤醒]APP名称
string pkgname = 3;                 // [APP下载][APP唤醒]APP pkgname
string appdesc = 6;                 // [APP下载]APP描述
string applogo = 7;                 // [APP下载]APP logo
string appversion = 8;              // [APP下载][下载合规五要素-必填]APP版本号
string appsize = 9;                 // [APP下载][下载合规五要素-必填]下载包大小
string appdeveloper = 10;           // [APP下载][下载合规五要素-必填]开发者信息
string appprivacypolicy = 11;       // [APP下载][下载合规五要素-必填]隐私协议链接
optional string apppermissionurl = 14;       // [APP下载][下载合规五要素-必填]权限列表地址
optional string downloadurl = 15;            // [APP下载]下载APP的地址
```
其中，**pkgname必传**<br>
### 使用喜马下载器
喜马下载器的优势：
* 喜马拉雅针对APP下载链路做了一系列优化，同时可以解锁一系列提升APP下载安装成功率的新广告样式。

使用喜马下载器的要求：
* 下载地址填充到downloadurl字段上，H5落地页填充到clickurl字段上，当ADX判断不满足下载弹窗要求（下载合规要素不全，或者客户端版本过低不支持下载弹窗）时将会打开H5落地页。
* 合规元素：带"下载合规五要素-必填"的字段（appversion/appdeveloper/appprivacypolicy/appsize/apppermissionurl）必传，pkgname必传
* appname/appdesc/applogo 三个字段强烈建议填写，否则下载弹窗不显示APP的名称、描述、logo影响用户体验
* 联系运营在后台配置开启喜马下载器
## 调起小程序要求
* BidResponse.SeatBid.Bid中的clicktype=5
* 要求DSP在响应中回传[BidResponse.SeatBid.Bid.AppInfo](https://github.com/xmlyads/adx/blob/master/rtb_proto.proto#L175)结构下的字段：
```protobuf
string dplink = 1;                  // [APP唤醒][小程序]唤起APP Scheme/小程序路径Path，iOS Universal Links也填充到该字段中
string wxminiprogramid = 13;        // [小程序] 小程序ID
```
其中小程序ID必传，dplink(小程序路径path）选填，不填的话会默认跳转到小程序首页。

详细字段情况可以参照：
* [喜马拉雅RTB协议](https://github.com/xmlyads/adx/blob/master/rtb_proto_v2.proto)
* [老版本喜马拉雅RTB协议](https://github.com/xmlyads/adx/blob/master/rtb_proto.proto)