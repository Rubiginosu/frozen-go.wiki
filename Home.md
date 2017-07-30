# 欢迎来到FrozenGo的wiki页面，这里将会介绍一些必要的东西</br>
_本文档适合FroznGov0.2.x和v0.3.x。。。_</br>
## 一,FrozenGo的运行模式：</br>
>简图如上。</br>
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

