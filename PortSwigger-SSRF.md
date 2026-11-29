#Server-side request forgery (SSRF)服务端请求伪造与黑名单绕过
##关卡一：Basic SSRF against the local server
**目标**：删除carlos这个用户，后端有一个检查库存的功能，会向用户指定的URL发起请求
**攻击payload**:http://localhost/admin/delete?username=carlos
**原理**：1.抓包后找到stockApi参数
          2.修改参数为http://localhost/admin/delete?username=carlos
          3.让服务器自己访问自己，绕过外围防火墙【我自己内部自己还不能删除吗】
          4.F12发现innerHTML参数，会直接将源码返回页面

##关卡二：SSRF with blacklist-based input filter【黑名单警告】
**目标**:在黑名单防护下删掉carlos
**攻击payload**:http://127.1/Admin/delete?username=carlos
**原理**：1.抓包stockApi参数
          2.修改参数http://127.1/Admin/delete?username=carlos
          3.127.1本地地址为127.0.0.1但是查询做了限制。改为127.1会自动填充【化个妆】
          4.Admin小写被限制替换为大写绕过限制
