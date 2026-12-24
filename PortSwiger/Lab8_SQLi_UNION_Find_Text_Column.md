PortSwigger SQL Injection Lab 8 - UNION 攻击寻找文本回显列
 
一、靶场信息
 
平台：PortSwigger Web Security Academy
模块：SQL Injection
关卡：SQL injection UNION attack, finding a column containing text
难度：PRACTITIONER
目标：确定原查询的列数，找出兼容文本字符串的列，并让页面显示题目指定的随机字符串。
 
二、漏洞原理
 
category 参数存在 SQL 注入。后台查询大概有 3 列。
ORDER BY N 可判断列数。
UNION SELECT 必须和原查询列数一致；NULL 可以兼容任意类型，字符串只能放在文本类型列。
因此先分别把 'a' 放到第 1、2、3 列，哪一列不报错并能显示，就是文本列；再把目标随机字符串放入该列，页面显示即 Solved。
 
三、手工验证过程
1. 进入实验，记录题目要求的字符串，例如 2IWE9j。
2. 当前分类为 Pets。
3. 用 ORDER BY 判断列数：
Pets' order by 3-- - -> 200
Pets' order by 4-- - -> 500
得出列数为 3。
4. 寻找文本列：
Pets' union select 'a',null,null-- -
Pets' union select null,'a',null-- -
Pets' union select null,null,'a'-- -
找到能回显 'a' 的列，例如第 1 列。
5. 将目标字符串放入该列：
Pets' union select '2IWE9j',null,null-- -
页面出现 2IWE9j，靶场右上角变为 Solved。

<img width="2560" height="1600" alt="lab8_web_solved" src="https://github.com/user-attachments/assets/f982cafa-a3e2-44a9-8cf3-b8b53f3fffa5" />

<img width="2560" height="1600" alt="lab8_burp_union_text" src="https://github.com/user-attachments/assets/3cea444a-148b-4e4d-998c-c5fabb5977f6" />


四、Python 自动化脚本验证
 
脚本位置：Security-Scripts/SQLi/sqli-lab-08.py
 
运行命令：
python sqli-lab-08.py "https://<YOUR-LAB-ID>.web-security-academy.net" "Pets" "2IWE9j"
 
核心逻辑：
1. 用 order by 循环探测列数。
2. 得到列数后，生成 3 个位置的 union select payload，把目标字符串依次放到每一列，其他列为 NULL。
3. 检查状态码 200、无 Internal Server Error，并确认页面商品区出现目标字符串或页面出现 is-solved。
4. 找到匹配列后停止。

<img width="2560" height="1600" alt="lab8_python_success" src="https://github.com/user-attachments/assets/984223c4-c06d-412f-895b-2737f36e7258" />


五、关键知识点与踩坑总结
 
UNION SELECT 列数必须与原查询一致。
文本字符串只能放在兼容字符串类型的列，其他列用 NULL 占位。
目标字符串大小写必须与题目一致。
分类名必须用当前页面实际值，不能套用上一关。
末尾注释符统一写 -- -，空格不能少。
Burp 中用 Params 面板改 category，避免 Raw 请求行 Protocol error。
requests 用 params={"category": payload} 自动编码，避免引号/空格编码错误。
判断成功不能只看状态码 200，要排除错误页，并检查目标字符串在商品区出现或页面 is-solved。
脚本若要与浏览器同步 Solved，需要带浏览器当前 session Cookie。 
requests 用 params={"category": payload} 自动编码，避免引号/空格编码错误。
判断成功不能只看状态码 200，要排除错误页，并检查目标字符串在商品区出现或页面 is-solved。
脚本若要与浏览器同步 Solved，需要带浏览器当前 session Cookie。 
