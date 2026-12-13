#OS command injection
##关卡一：OS command injection, simple case
**目标**：输入whoami拿到用户主机名
**攻击payload**：;whoami
**原理**：bp抓包，在storeID后面输入';whoami'

##关卡二：Blind OS command injection with time delays【时间加命令】
**目标**：输入命令并让服务器延迟10秒
**攻击payload**:email=x||ping+-c+10+127.0.0.1||
**原理**：1.BP抓包
          2.修改email参数为email=x||ping+-c+10+127.0.0.1||
             ||分隔符   ping -c 10 127.0.0.1发送10个包造成10秒延迟
          3.最后的||收尾避免后续原有代码造成错误
          
