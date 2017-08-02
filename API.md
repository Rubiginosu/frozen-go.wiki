# API接口
> 虽然我们提供了SDK但是这毕竟只有PHP语言，而且也没有阐述其余的文件传输等通信的具体内容。所以我们将再次叙述<br />
## 接口说明：
FrozenGo的接口分为：
* Panel连接Daemon所使用的短Socket接口
* 用户获取实时输入输出的长连接接口
* 文件上传和下载接口 <br />
------------

前两个接口，都是由dmserver负责的，默认监听**52023**号端口
而文件传输，又是另外一回事了，由filetrans规定了传输协议和基本实现，默认监听**52025**号端口
## 接口详细说明
### Panel短接口
1. 发送-响应 <br />
短接口都是在发送请求后响应，而且只进行一次处理，在请求发送以后服务器主动关闭连接
2. 通讯过程 <br />
如果您希望和Daemon进行通讯，请尊从如下模式：
-----------
* 与Daemon建立连接。
* 写入json格式的接口请求体(InterfaceRequest)，接口请求体是一个对象，包含了Auth字段和Req(请求主体）
什么是InterfaceRequest?,它的结构如下：<br />
![InterfaceRequest](https://github.com/Rubiginosu/frozen-go/raw/master/images/Golang_InterfaceRequest.png) <br />
它就好像是一个对象一样。Auth是String类型的验证Code，Req包含请求主体 Auth出错将使用不了任何接口！
Request的结构如下所示 <br />
![Request](https://github.com/Rubiginosu/frozen-go/raw/master/images/Golang_Request.png)<br />
Method 将被用于判定操作 <br />
OperateID 是要操作的服务器ID （需要时） <br />
Message 是一些其他信息 <br />
* Daemon将返回一个返回体的格式，json格式如下: <br />
`
{"Status":0,"Message":string}
`
3. 通讯接口
* List 该接口用于得到一串服务器信息,返回服务器信息的数组<br />
Sending:`{"Auth":"987IsA1MWIa68yQcvMfy","Req":{"Method":"List","OperateID":0,"Message":""}}` <br />
Result:`{"Status":0,"Message":"[{\"ID\":0,\"Name\":\"1\",\"Executable\":\"1024\",\"Status\":0,\"MaxMemory\":1024,\"MaxHardDisk\":1024}]"}
`