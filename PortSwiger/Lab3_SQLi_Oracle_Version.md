PortSwigger SQL Injection Lab 3 - Oracle 数据库类型与版本查询
1. 靶场信息
平台：PortSwigger Web Security Academy
模块：SQL Injection
关卡：SQL injection attack, querying the database type and version on Oracle
难度：PRACTITIONER
目标：利用 SQL 注入查询 Oracle 数据库的类型和版本字符串，并让它显示在网页上。
2. 漏洞原理
商品分类筛选参数 category 存在 SQL 注入。后台查询推测为：
SELECT ... FROM products WHERE category = '用户输入'
该关卡使用 Oracle 数据库，因此需要注意三个语法特点：
(1) Oracle 的 SELECT 语句必须带 FROM dual，dual 是 Oracle 的虚拟表。
(2)需要先判断原查询有几列，再找到哪一列会回显到页面，最后用 UNION SELECT 联合查询读取版本信息。
(3) Oracle 的数据库版本信息位于视图 v$version 的 banner 列中。 
3. 手工验证过程
第一步：判断列数
在 Burp Suite 的 Params 面板中，将 category 参数改为：
Tech gifts' order by 2--
放行后页面正常显示，说明至少有 2 列。
再改为：
Tech gifts' order by 3--
页面返回 500 Internal Server Error，说明第 3 列不存在，原查询共 2 列.
第二步：找回显位
在 Params 面板中，将 category 改为：
Tech gifts' union select 'a','b' from dual--
发送后，页面成功回显了 a 和 b，说明两列都可以作为回显位，同时确认数据库为 Oracle（需要使用 FROM dual）。
第三步：查询 Oracle 版本
将 category 改为：
Tech gifts' union select banner,null from v$version--
发送后，页面显示类似：
Oracle Database 11g Express Edition Release 11.2.0.2.0...
靶场右上角变为绿色 Solved。
<img width="2560" height="1600" alt="lab3_web_solved" src="https://github.com/user-attachments/assets/33f713bf-9c1a-4e67-a520-d4185c61cbb8" />
<img width="2560" height="1600" alt="lab3_burp_version" src="https://github.com/user-attachments/assets/866c46c1-9db8-46f7-a88c-e7c66df85357" />
4. 关键知识点
Oracle 注入需要 FROM dual。
Oracle 版本查询视图是 v$version，字段是 banner。
UNION SELECT 列数必须和原查询一致，原查询是 2 列，因此用 banner,null 或 null,banner 占位。
在 Burp Repeater 的 Raw 请求行手改容易破坏 HTTP 请求行格式导致 Protocol error，建议在 Params 面板修改参数，让 Burp 自动处理编码。 

Oracle 版本查询视图是 v$version，字段是 banner。
UNION SELECT 列数必须和原查询一致，原查询是 2 列，因此用 banner,null 或 null,banner 占位。
在 Burp Repeater 的 Raw 请求行手改容易破坏 HTTP 请求行格式导致 Protocol error，建议在 Params 面板修改参数，让 Burp 自动处理编码。 
