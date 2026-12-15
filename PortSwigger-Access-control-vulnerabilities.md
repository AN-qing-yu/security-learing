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
