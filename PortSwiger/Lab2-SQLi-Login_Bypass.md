PortSwigger SQL Injection Lab 2 - 登录绕过（Login Bypass）
1. 靶场信息
平台：PortSwigger Web Security Academy
模块：SQL Injection
关卡：SQL injection vulnerability allowing login bypass
难度：APPRENTICE
目标：利用 SQL 注入漏洞，在不提供正确密码的情况下，以 administrator 用户身份登录。
2. 漏洞原理
后台登录验证的 SQL 语句推测为：SELECT * FROM users WHERE username = '用户输入' AND password = '用户输入'
正常登录时，只有用户名和密码同时匹配才会返回用户记录。
当 username 输入：administrator'-- -
拼接后的 SQL 语句变成：SELECT * FROM users WHERE username = 'administrator'-- -' AND password = 'randomtext'
 Payload 拆解：
 单引号 ' 提前闭合原本 username 的单引号。
-- 后面接空格是 SQL 注释符，将后面的 ' AND password = 'randomtext' 全部注释掉。
末尾再加一个 - 是为了保证 -- 后面的空格不被 HTTP/表单解析吞掉，使注释符稳定生效。
最终数据库实际执行的逻辑等价于：SELECT * FROM users WHERE username = 'administrator'
 只要 administrator 用户存在，就会直接返回该用户记录，密码验证被完全绕过。
3. 手工验证过程
(1)打开靶场登录页面。
(2)开启 Burp Suite 拦截。
(3)在登录框输入任意用户名和密码，点击登录。
(4) 拦截到 POST /login 请求，找到请求体中的 username 参数。
(5) 将 username 修改为：administrator'-- -
(6) 放行请求。
7. 服务器返回重定向，成功以 administrator 身份登录，靶场显示 Solved。
   <img width="2560" height="1600" alt="lab2_web_solved" src="https://github.com/user-attachments/assets/b56098c2-ba1b-4af1-8319-d991fcc482d6" />
4. Python 自动化脚本
脚本位置：
Security-Scripts/SQLi/sqli-lab-02.py
核心思路：
(1)使用 requests.Session() 保持 Cookie 会话。
(2)先 GET /login，用 BeautifulSoup 提取页面中的 csrf token。
(3)将 csrf、恶意用户名 administrator'-- -、任意密码一起 POST 到 /login。
(4)检查响应文本中是否出现 "Log out"，判断是否成功登录。
(5)通过 Burp 代理观察完整请求链。 
运行命令：python sqli-lab-02.py "https://<YOUR-LAB-ID>.web-security-academy.net/login" "administrator'-- -"
终端输出：[+]SQL injection successful!We have logged in as the administrator user.
<img width="2560" height="1600" alt="lab2_python_success" src="https://github.com/user-attachments/assets/ce4bb096-1782-49ff-8d2e-86c15c10ac61" />
5. Burp 抓包验证
通过 Burp Suite 的 HTTP history 可以看到完整自动化攻击链：
1. GET /login → 200：获取登录页和 CSRF token。
2. POST /login → 302：携带恶意 username 登录成功，服务器重定向。
3. GET /my-account?id=administrator → 200：成功进入管理员账户页面。 
<img width="2560" height="1600" alt="lab2_burp_history" src="https://github.com/user-attachments/assets/c21555b5-4c36-4896-827b-f2c0357a8115" />
6. 关键知识点
SQL 注入中，-- 是注释符，-- 后必须有空格，否则可能不生效。
遇到 CSRF Token 时，自动化脚本不能只发 POST，要先 GET 页面提取 token。
requests.Session() 可以自动保持 Cookie，模拟浏览器连续会话。
判断登录是否成功，可以寻找响应中的特征字符串，例如 "Log out"。判断登录是否成功，可以寻找响应中的特征字符串，例如 "Log out"。
截图和报告中必须对真实靶场 URL、Cookie、session 等信息打码。
