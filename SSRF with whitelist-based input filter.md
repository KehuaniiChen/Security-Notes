# [漏洞类型] - [靶场名称/真实环境]

## 🎯 1. 漏洞概述
SSRF漏洞导致服务器被当作跳板，访问内网敏感资产。

## 🛠️ 2. 复现环境
- **靶场地址**: PortSwigger 
- **防御机制**: 黑名单过滤 / 白名单校验 
- **测试工具**: Burp Suite 

## 🔍 3. 攻击面发现与测试过程
### 3.1 寻找输入点
靶场给了一个白名单stock.weliketoshop.net，根据一个已知的白名单访问内部服务器完成渗透

### 3.2 基线测试（测试防御机制）
利用@分隔字符和#截断字符不断测试burp反馈，利用 %2540等双重编码绕开检测，失败案例如下图：
<img width="1527" height="807" alt="image" src="https://github.com/user-attachments/assets/348b3dc4-ff66-42fd-9729-e2d4fdce171a" />
<img width="1538" height="791" alt="image" src="https://github.com/user-attachments/assets/a306366d-7665-420e-8983-604770ca3e07" />
<img width="1515" height="812" alt="image" src="https://github.com/user-attachments/assets/b82cd2e2-6231-4e76-be7c-ec0a88eee3e6" />


## 💥 4. 终极 Payload 与破局思路（核心加分项）
最终payload:http://127.0.0.1%2523%40stock.weliketoshop.net/ 
<img width="1917" height="457" alt="image" src="https://github.com/user-attachments/assets/eae51e67-4060-4324-b981-fdf08fdd22cb" />


**核心逻辑剖析：**
利用@把白名单stock.weliketoshop.net放在后置位通过检测，在利用双重编码%2523注释掉不需要的内容，让服务器只访问本地地址127.0.0.1。

