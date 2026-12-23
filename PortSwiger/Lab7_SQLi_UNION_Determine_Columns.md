# PortSwigger SQL Injection Lab 7 - UNION 攻击判断列数

## 1. 靶场信息

平台：PortSwigger Web Security Academy
模块：SQL Injection
关卡：SQL injection UNION attack, determining the number of columns returned by the query
难度：PRACTITIONER
目标：通过 SQL 注入确定原查询返回的列数。

## 2. 漏洞原理

商品分类筛选参数 category 存在 SQL 注入。后台查询推测为：

SELECT ... FROM products WHERE category = '用户输入'

ORDER BY N 表示按第 N 列排序。如果 N 大于原查询列数，数据库会报错 500；如果 N 小于等于列数，页面正常返回 200。

也可以使用 UNION SELECT NULL 递增 NULL 数量：当列数与原查询一致时，不再报错。

## 3. 手工验证过程

在 Burp Suite 的 Params 面板中，将 category 参数依次改为：

Pets' order by 1-- -
Pets' order by 2-- -
Pets' order by 3-- -
Pets' order by 4-- -

结果：
order by 1/2/3 均返回 200；
order by 4 返回 500 Internal Server Error。

说明第 4 列不存在，原查询返回 3 列。

再用 UNION SELECT 验证：

Pets' union select null,null,null-- -

状态码 200，页面正常返回，证明列数匹配。

<img width="2560" height="1600" alt="lab7_web_solved " src="https://github.com/user-attachments/assets/3b26b114-bedf-4ec0-985d-73c4fa4fe913" />


## 4. Python 自动化脚本验证

脚本位置：

Security-Scripts/SQLi/sqli-lab-07.py

核心逻辑：
1. 循环发送 category' order by N-- -。
2. 遇到 500 或 Internal Server Error，返回 N-1 作为列数。
3. 根据列数构造 union select null,...-- - 验证。

终端输出示例：

[*]payload: Pets' order by 1-- -
[*] order by 1 状态码: 200
[*]payload: Pets' order by 2-- -
[*] order by 2 状态码: 200
[*]payload: Pets' order by 3-- -
[*] order by 3 状态码: 200
[*]payload: Pets' order by 4-- -
[*] order by 4 状态码: 500
[+]查询返回列数:3

<img width="2560" height="1600" alt="lab7_python_success" src="https://github.com/user-attachments/assets/9f926132-8ae7-4a46-83e7-40a1aed91694" />


## 5. 关键知识点与踩坑总结

ORDER BY N 判断列数：N 正常，N+1 报 500。
UNION SELECT 列数必须与原查询一致，本关为 3 列。
UNION SELECT 用 NULL 占位可避免数据类型不兼容。
-- 后必须有空格保护，统一写 -- -。
分类名必须用页面实际存在的名称（本关为 Pets）。
脚本拼 URL 时 /filter 前必须有斜杠，参数名必须是 category。
requests 使用 params 传参可自动 URL 编码，避免 Protocol error。
脚本只发 ORDER BY 不会触发实验 Solved；需再发列数匹配的 UNION SELECT NULL 请求。
脚本与浏览器若不在同一 session Cookie，浏览器页面可能不会同步变绿，需带浏览器 Cookie 或手动访问一次成功 UNION URL。
requests 使用 params 传参可自动 URL 编码，避免 Protocol error。
脚本只发 ORDER BY 不会触发实验 Solved；需再发列数匹配的 UNION SELECT NULL 请求。
脚本与浏览器若不在同一 session Cookie，浏览器页面可能不会同步变绿，需带浏览器 Cookie 或手动访问一次成功 UNION URL。
