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
它就好像是一个对象一样。Auth是String类型的验证Code，Req包含请求主体
Request的结构如下所示 <br />
![Request](https://github.com/Rubiginosu/frozen-go/raw/master/images/Golang_Request.png)<br />
Method 将被用于判定操作 <br />
OperateID 是要操作的服务器ID （需要时） <br />
Message 是一些其他信息 <br />## 一,FrozenGo的运行模式：</br>

## 本文档主要说明在panel或用户浏览器在与daemon部分交流时的交流规范和协议模式
## 二，传输模式
>1，传输过程中请全程使用socket链接服务器，FrozenGo默认的socket端口是52023
>2,所有的传输都是json结构的，请不要加入\0的字符串结束符！否则会导致daemon反序列化失败。
## 三，请求结构
>1,InterfaceRequest
>>这是最基本的请求结构，无论任何东西和daemon交流，都必须以这样的格式来请求，它包含了两个字段，第一个字段是Auth（Authentication），用于检查权限Req字段包含了请求主体，他的结构是Request，这是我们下一个要说明的结构了
>2，Request
>>FrozenGo的所有请求的请求主体。
>>这是他的结构，Method通常为操作方法，OperateID为操作对象，Message为操作的附加消息
## 四，响应结构
>1，Response
>>FrozenGo的统一响应结构，结构如下：
>>Status 指示了该请求的执行结果，0为成功，-1为有异常出现
>>Message包含了该请求的响应信息，如果Status为-1则包含异常信息