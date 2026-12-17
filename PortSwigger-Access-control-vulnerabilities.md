# Access control vulnerabilities【越权】
## 关卡一：Unprotected admin functionality
**目标**：删除calors
**攻击payload**:在URL后面输入/robots.txt,进入后看到/administrator-panel将其替换
**原理**：越权问题，利用文件的日志拿到管理员权限，删除

## 关卡二：Insecure direct object references
**目标**：拿到carlos的密码
**原理**：1.点击Live chat ，进入View transcript
          2.将文件名修改
          3.在拿到的文件里找到密码

## 关卡三：User role controlled by request parameter【伪造管理员令牌】
**目标**：越过管理员，删除carlos用户
**攻击payload**:1.抓包将Admin=flase修改为true2.访问/admin删除
**原理**：后端直接信任了前端的身份，没有进行二次核查【神说我是管理员直接信任了，没有怀疑】

## 关卡四：URL-based access control can be circumvented【URL绕过】
**目标**：删除carlos
**攻击payload**：X-Original-Url: /admin/delete
**原理**：1.访问管理员面板发现无法访问，抓包，修改请求头'GET /'，添加'X-Original-Url: /admin'【内部黑话，后端认了】
          2.删除时修改为 GET /?username=carlos HTTP/2【指定路径】
                        X-Original-Url: /admin/delete
## 总结：我了解到了对方公司内部的黑话（X-Original-Url:），伪造了一条工作指令（X-Original-Url: /admin/delete），但是没有人核查我到底有没有这个权限，他直接执行了我的命令
