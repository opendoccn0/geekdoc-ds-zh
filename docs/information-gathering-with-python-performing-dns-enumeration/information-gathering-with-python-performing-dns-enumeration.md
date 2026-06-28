# Python 信息收集：DNS 枚举、IP 地址地理定位、高级端口扫描等




## 使用Python进行信息收集

探索如何使用Python执行DNS枚举、IP地址地理定位、端口扫描等操作。

![](img/d89b71af8e0203e42caafc5fced6524e_0_0.png)

## 关于作者

我是一名自学成才的Python程序员，热衷于构建自动化脚本和道德黑客工具，因为我对网络安全、网络爬虫以及任何涉及数据的事物都充满热情。
我的真名是阿卜杜拉迪姆·法德赫利（Abdeladim Fadheli），在网络上以[Abdou Rockikz](https://github.com/AbdouRockikz)的身份为人所知。Abdou是Abdeladim的简称，Rockikz是我的化名；你可以叫我Abdou！
我编程已经超过六年了，学习了Python，我想我这辈子都离不开它了。我制作这本电子书是为了分享我所知道的关于Python与信息安全协同工作的知识。
如果你有任何疑问，请随时[在此联系我](https://100daysofcode.withgoogle.com/)。

## 前言

欢迎来到迷人的网络安全世界，这是一个防御与攻击、加密与解密、锁定与解锁不断相互作用的领域。这本迷你书是我们《使用Python进行道德黑客》系列的一部分，该系列深入探讨了渗透测试中涉及的许多技术。
本书的目的不是宣扬恶意黑客行为，而是深入探讨道德黑客和网络安全的世界。这里分享的技能和技术旨在为你——读者——提供必要的知识和理解，以测试和加强系统的安全性，或投身于网络安全职业。
本书的每个部分都经过精心设计，既提供信息又注重实践，为你提供关于如何执行各种信息收集技术的清晰、分步说明。

感谢你与我一同踏上这段旅程。我希望你在深入网络安全世界时，能发现这本书内容丰富、引人入胜，最重要的是，能给你带来启发。
欢迎踏上这段旅程。让我们开始收集关于目标的信息吧！

## 声明与免责

本书的作者对本书中讨论的工具或想法造成的任何人身伤害和/或财产损失概不负责。我建议你在测试文件、机器或网络上尝试本书的工具。未经许可，请勿在任何目标上使用任何脚本。
本书包含的信息旨在促进负责任和合乎道德的使用。必须强调的是，本书的目的是让读者掌握识别、理解和防御这些威胁所需的知识，而不是创建或分发有害软件。滥用本书中介绍的知识来创建或传播恶意软件是非法且不道德的。强烈建议读者不要参与任何此类活动，否则可能面临严重的法律和财务后果。

## 简介

信息收集是从目标系统收集信息的过程。这是任何渗透测试或安全评估的第一步。在本章中，我们将涵盖以下主题：
**提取域名信息**：我们将使用WHOIS数据库和DNS枚举来提取域名信息。我们还将有机会使用Python中的`requests`库构建一个子域名枚举工具。
**提取IP地址地理位置**：我们将使用IPinfo服务从IP地址获取地理位置信息。
**端口扫描与枚举**：首先，我们将构建一个简单的端口扫描器，然后使用`sockets`库深入探讨一个多线程（即更快）的端口扫描器。之后，我们将使用Python的Nmap工具来枚举目标系统上的开放端口。

## 提取域名信息

域名是标识网络域的字符串。它代表一个IP资源，例如托管网站的服务器或只是访问互联网的计算机。简单地说，我们熟知的域名就是人们在浏览器URL中输入以访问的网站地址。

要获取关于特定域名的信息，你必须使用WHOIS。WHOIS是一种查询和响应协议，常用于查询存储已注册域名的数据库。它以人类可读的格式保存和提供内容。

由于每个域名都注册在这个数据库中，我们可以简单地查询此数据库以获取信息。我们可以使用Python中的`python-whois`库来完成此操作，这大大简化了过程。要安装它，请打开终端或命令提示符并输入以下内容（你必须已安装Python 3并将其添加到PATH中）：

```
$ pip install python-whois requests
```

稍后我们还将使用`requests`来扫描子域名。

## 验证域名

在提取域名信息之前，我们必须知道该域名是否存在。以下函数可以很好地处理这个问题：

```
### domain_validator.py
import whois  # pip install python-whois

def is_registered(domain_name):
    """A function that returns a boolean indicating
    whether a `domain_name` is registered"""
    try:
        w = whois.whois(domain_name)
    except Exception:
        return False
    else:
        return bool(w.domain_name)
```

我们使用`try`、`except`和`else`块来验证域名。`whois`模块中的`whois()`函数接受域名作为第一个参数，如果成功，它返回WHOIS信息作为一个`whois.parser.WhoisCom`对象；如果域名不存在，则抛出`whois.parser.PywhoisError`错误。

因此，我们只需使用通用的Python `Exception`类捕获异常，并在这种情况下返回`False`。否则，如果域名存在，我们使用`bool()`函数包装域名，只要对象包含内容（例如非空列表，如我们的例子），该函数就会评估为`True`。

让我们尝试在现有域名（如google.com）上运行我们的函数，并在虚假域名上重新运行：

```
if __name__ == "__main__":
    print(is_registered("google.com"))
    print(is_registered("something-that-do-not-exist.com"))
```

保存文件并命名为`domain_validator.py`，然后运行：

```
$ python domain_validator.py
```

输出：

```
True
False
```

正如预期的那样！现在我们将在接下来的部分中使用此函数，仅提取已注册域名的信息。

### 提取域名WHOIS信息

在与之前的domain_validator.py脚本相同的目录中打开一个新的Python文件，将其命名为类似`domain_whois.py`的名称，并放入以下代码：

```
import whois
from domain_validator import is_registered

domain_name = "google.com"
if is_registered(domain_name):
    whois_info = whois.whois(domain_name)
    # print the registrar
    print("Domain registrar:", whois_info.registrar)
    # print the WHOIS server
    print("WHOIS server:", whois_info.whois_server)
    # get the creation time
    print("Domain creation date:", whois_info.creation_date)
    # get expiration date
    print("Expiration date:", whois_info.expiration_date)
    # print all other info
    print(whois_info)
```

如果域名已注册，那么我们继续打印有关此域名的最有用信息，包括注册商（管理域名预订的公司，如GoDaddy、NameCheap等）、WHOIS服务器以及域名的创建和到期日期。我们还打印出所有提取的信息。

尽管我强烈建议你亲自运行代码，但我也会在这里分享我的输出：

```
Domain registrar: MarkMonitor, Inc.
WHOIS server: whois.markmonitor.com
Domain creation date: [datetime.datetime(1997, 9, 15, 4, 0), datetime.datetime(1997, 9, 15, 7, 0)]
Expiration date: [datetime.datetime(2028, 9, 14, 4, 0), datetime.datetime(2028, 9, 13, 7, 0)]
```

打印`whois_info`对象时，你会发现许多我们没有手动提取的信息，例如`name_servers`、`emails`、`country`等。

## DNS枚举

DNS枚举是收集有关特定域名DNS配置信息的过程。它是最常见的侦察技术之一，可用于多种目的，例如识别名称服务器、了解特定域名中使用的电子邮件服务等等。
我们将使用Python中的`dnspython`库来帮助我们方便地执行DNS查询和解析响应。让我们安装它：

```
$ pip install dnspython
```

一旦库安装完毕，打开一个新的Python文件`dns_enumeration.py`，并添加以下内容：

```
import dns.resolver

### Set the target domain and record type
target_domain = "thepythoncode.com"
record_types = ["A", "AAAA", "CNAME", "MX", "NS", "SOA", "TXT"]

### Create a DNS resolver
resolver = dns.resolver.Resolver()
for record_type in record_types:
```



我们定义了最常见的 DNS 记录类型：`A`、`AAAA`、`CNAME`、`MX`、`NS`、`SOA` 和 `TXT`。你可以查看[这个维基百科页面](https://en.wikipedia.org/wiki/List_of_DNS_record_types)来了解所有可用的 DNS 记录及其功能。

我们创建 `Resolver` 对象，并使用 `resolve()` 方法。该方法接受目标域名和记录类型作为参数，以提取 DNS 信息。

```python
### Perform DNS lookup for the target domain and record type
try:
    answers = resolver.resolve(target_domain, record_type)
except dns.resolver.NoAnswer:
    continue
### Print the DNS records found
print(f"DNS records for {target_domain} ({record_type}):")
for rdata in answers:
    print(rdata)
```

以下是我的输出：

```
$ python dns_enumeration.py

DNS records for thepythoncode.com (A):
99.81.207.218
52.19.6.38
34.247.123.251
DNS records for thepythoncode.com (MX):
0 thepythoncode-com.mail.protection.outlook.com.
DNS records for thepythoncode.com (NS):
sparrow.ezoicns.com.
siamese.ezoicns.com.
giraffe.ezoicns.com.
manatee.ezoicns.com.
DNS records for thepythoncode.com (SOA):
giraffe.ezoicns.com. awsdns-hostmaster.amazon.com.
1 7200 900 1209600 86400
DNS records for thepythoncode.com (TXT):
"v=spf1 include:spf.protection.outlook.com -all"
"NETORGFT 5410317 .onmicrosoft.com"
"google-site-verification=yJTOgIk39vl3779N3QhPF-mAR36QE00J6LdXHeID4fM"
```

太棒了！这里有很多有用的信息：
- 我们可以看到 `thepythoncode.com` 映射到三个不同的 IP 地址（A 记录）；然后我们可以使用 IPInfo 等服务来了解更多关于这些 IP 地址的信息（我们将在下一节看到）。
- MX（邮件交换）记录用于标识负责处理域名传入邮件的服务器。在我们的例子中，我们清楚地看到该域名正在使用 Outlook 服务。
- 对于 NS 记录，`thepythoncode.com` 有四个来自 `ezoicns.com` 的不同域名服务器。NS 标识负责处理该域名 DNS 查询的 DNS 服务器。换句话说，当客户端（例如普通的 Web 浏览器）想要查找 `thepythoncode.com` 的 IP 地址时，它将向这些 DNS 服务器之一查询信息。
- `SOA` 记录包含有关区域的管理信息以及有关 DNS 配置的其他信息，例如 DNS 记录的生存时间（`TTL`）。
- 最后，`TXT` 记录存储与域名关联的任意文本数据。在我们的例子中，`TXT` 记录包含各种验证代码和其他信息，这些信息被不同的服务用来验证它们是否有权访问该域名。例如，记录 "`google-site-verification=yJTOgIk39vl3779N3QhPF-mAR36QE00J6LdXHeID4fM`" 被 Google 用于验证网站所有者是否有权访问其域名的 Google 服务。
- `TXT` 记录中的 `SPF`（[发件人策略框架](https://www.cloudflare.com/learning/email-security/dmarc-dkim-spf/)）记录有助于防止电子邮件垃圾邮件和欺骗，因为它们包含关于哪些服务器被允许为特定域名发送电子邮件的指令，这些指令提供给接收邮件的服务器。

## 扫描子域名

简单来说，子域名是另一个域名的一部分。例如，Google 有一个 Google Docs 应用程序，该应用程序的 URL 结构是 [https://docs.google.com](https://docs.google.com)。因此，这是原始 google.com 域名的一个子域名。

查找特定网站的子域名可以让您探索其整个域名基础设施。作为渗透测试人员，这个工具在信息收集方面非常方便。

我们将在这里使用的技术是字典攻击；换句话说，我们将测试该特定域名的所有常见子域名。每当我们从服务器收到响应时，这就是子域名存活的指标。

要开始使用该工具，我们必须安装 `requests` 库（如果尚未安装）：

```
$ pip install requests
```

创建一个新的 Python 文件，命名为 `subdomain_scanner.py`，并添加以下内容：

```python
import requests
### the domain to scan for subdomains
domain = "google.com"
```

现在我们需要一个庞大的子域名列表来进行扫描。我使用了一个包含 100 个子域名的列表仅用于演示，但在现实世界中，如果你想发现所有子域名，你必须使用更大的列表。查看[这个 GitHub 仓库](https://github.com/)，其中包含多达 10K 个子域名。

获取该仓库中的一个文本文件，并将其放在当前目录下，命名为 `subdomains.txt`。如前所述，在我的例子中，我带来了[100 个子域名的列表](https://github.com/)。

让我们读取这个子域名列表文件：

```python
### read all subdomains
with open("subdomains.txt") as file:
    # read all content
    content = file.read()
    # split by new lines
    subdomains = content.splitlines()
```

我们使用 Python 内置的 `open()` 函数打开文件；然后我们调用文件对象的 `read()` 方法来加载内容，接着我们简单地使用 `splitlines()` 字符串操作来创建一个包含所有行（在我们的例子中是子域名）的 Python 列表。

如果你不确定 `with` 语句，它只是帮助我们在退出 `with` 块时关闭文件，这样代码看起来更整洁。

现在 `subdomains` 列表包含了我们想要测试的子域名。让我们开始循环：

```python
### a list of discovered subdomains
discovered_subdomains = []
for subdomain in subdomains:
    # construct the url
    url = f"http://{subdomain}.{domain}"
    try:
        # if this raises an ERROR, that means the subdomain does not exist
        requests.get(url)
    except requests.ConnectionError:
        # if the subdomain does not exist, just pass, print nothing
        pass
    else:
        print("[+] Discovered subdomain:", url)
        # append the discovered subdomain to our list
        discovered_subdomains.append(url)
```

首先，我们构建适合发送请求的 URL，然后使用 `requests.get()` 函数从服务器获取 HTTP 响应；当服务器没有响应时，这将引发 `ConnectionError` 异常。这就是为什么我们将其包装在 `try` / `except` 块中。

当异常没有被引发时，子域名存在，我们将其添加到 `discovered_subdomains` 列表中。让我们将所有发现的子域名写入一个文件：

```python
### save the discovered subdomains into a file
with open("discovered_subdomains.txt", "w") as f:
    for subdomain in discovered_subdomains:
        print(subdomain, file=f)
```

保存文件并运行它：

```
$ python subdomain_scanner.py
```

发现子域名将需要一些时间，特别是如果你使用更大的列表。为了加快这个过程，你可以更改 `requests.get()` 函数中的 `timeout` 参数，并将其设置为 2 或 3（秒）。以下是我的输出：

```
E:\repos\hacking-tools-book\domain-names>python subdomain_scanner.py
[+] Discovered subdomain: http://www.google.com
[+] Discovered subdomain: http://mail.google.com
[+] Discovered subdomain: http://m.google.com
[+] Discovered subdomain: http://blog.google.com
[+] Discovered subdomain: http://admin.google.com
[+] Discovered subdomain: http://news.google.com
[+] Discovered subdomain: http://support.google.com
[+] Discovered subdomain: http://mobile.google.com
[+] Discovered subdomain: http://docs.google.com
[+] Discovered subdomain: http://calendar.google.com
[+] Discovered subdomain: http://web.google.com
[+] Discovered subdomain: http://email.google.com
[+] Discovered subdomain: http://images.google.com
[+] Discovered subdomain: http://video.google.com
[+] Discovered subdomain: http://api.google.com
[+] Discovered subdomain: http://search.google.com
[+] Discovered subdomain: http://chat.google.com
[+] Discovered subdomain: http://wap.google.com
[+] Discovered subdomain: http://sites.google.com
[+] Discovered subdomain: http://ads.google.com
[+] Discovered subdomain: http://apps.google.com
[+] Discovered subdomain: http://download.google.com
[+] Discovered subdomain: http://store.google.com
[+] Discovered subdomain: http://files.google.com
[+] Discovered subdomain: http://sms.google.com
[+] Discovered subdomain: http://ipv4.google.com
```

或者，你可以使用线程来加快这个过程。幸运的是，我已经为此制作了一个脚本。你可以自由查看[这里](https://example.com/here)。



## 整合所有功能

既然我们已经掌握了获取域名WHOIS信息和发现子域的代码，现在让我们创建一个能完成所有这些功能的单一Python脚本：

```python
import requests
import whois
import dns.resolver
import argparse

def is_registered(domain_name):
    """
    一个返回布尔值的函数，用于指示
    `domain_name` 是否已注册
    """
    try:
        w = whois.whois(domain_name)
    except Exception:
        return False
    else:
        return bool(w.domain_name)

def get_discovered_subdomains(domain, subdomain_list,
                              timeout=2):
    # 已发现的子域列表
    discovered_subdomains = []
    for subdomain in subdomain_list:
        # 构建url
        url = f"http://{subdomain}.{domain}"
        try:
            # 如果这里引发连接错误，则意味着
            # 子域不存在
            requests.get(url, timeout=timeout)
        except requests.ConnectionError:
            # 如果子域不存在，直接跳过，不打印
            # 任何内容
            pass
        else:
            print("[+] Discovered subdomain:", url)
            # 将发现的子域添加到我们的列表中
            discovered_subdomains.append(url)

    return discovered_subdomains

def resolve_dns_records(target_domain):
    """一个解析目标域DNS记录的函数"""
    # 要解析的记录类型列表
    record_types = ["A", "AAAA", "CNAME", "MX", "NS", "SOA", "TXT"]
    # 创建DNS解析器
    resolver = dns.resolver.Resolver()
    for record_type in record_types:
        # 执行目标域和记录类型的DNS查询
        try:
            answers = resolver.resolve(target_domain, record_type)
        except dns.resolver.NoAnswer:
            continue
        # 找到的DNS记录
        print(f"DNS records for {target_domain} ({record_type}):")
        for rdata in answers:
            print(rdata)

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="域名信息提取器，使用WHOIS数据库并扫描子域")
    parser.add_argument("domain", help="不带http(s)的域名")
    parser.add_argument("-t", "--timeout", type=int, default=2,
                        help="连接超时时间（秒），默认为2")
    parser.add_argument("-s", "--subdomains", default="subdomains.txt",
                        help="包含要扫描的子域列表的文件路径，默认为subdomains.txt")
    parser.add_argument("-o", "--output",
                        help="生成发现的子域的输出文件路径，默认为{domain}-subdomains.txt")

    # 解析命令行参数
    args = parser.parse_args()
    if is_registered(args.domain):
        whois_info = whois.whois(args.domain)
        # 打印注册商
        print("Domain registrar:", whois_info.registrar)
        # 打印WHOIS服务器
        print("WHOIS server:", whois_info.whois_server)
        # 获取创建时间
        print("Domain creation date:", whois_info.creation_date)
        # 获取过期日期
        print("Expiration date:", whois_info.expiration_date)
        # 打印所有其他信息
        print(whois_info)
    print("=" * 50, "DNS records", "=" * 50)
    resolve_dns_records(args.domain)
    print("=" * 50, "Scanning subdomains", "=" * 50)
    # 读取所有子域
    with open(args.subdomains) as file:
        # 读取所有内容
        content = file.read()
        # 按换行符分割
        subdomains = content.splitlines()
        discovered_subdomains = get_discovered_subdomains(args.domain, subdomains)
        # 使发现的子域文件名依赖于域名
        discovered_subdomains_file = f"{args.domain}-subdomains.txt"
        # 将发现的子域保存到文件中
        with open(discovered_subdomains_file, "w") as f:
            for subdomain in discovered_subdomains:
                print(subdomain, file=f)
```

这段代码包含了我们在整个部分中所做的所有内容：

我们将子域扫描器包装在一个函数中，该函数接受目标域、要扫描的子域列表和超时时间（以秒为单位）。我们还将DNS枚举脚本包装在一个函数中，以便在主代码中使用。我们使用`argparse`模块来解析从命令行传递的参数。你可以传递`--help`来验证它们。

## 运行代码

我已经将文件保存为`domain_info_extractor.py`。让我们运行一下：

```
$ python domain_info_extractor.py google.com
```

这将首先获取WHOIS信息，然后发现子域。如果你觉得有点慢，可以将超时时间减少到，比如一秒：

```
$ python domain_info_extractor.py google.com -t 1
```

你可以将子域列表更改为[更大的列表](https://example.com/larger_one)：

```
$ python domain_info_extractor.py google.com -t 1 --subdomains subdomains-10000.txt
```

既然这是一本实践手册，一个很好的挑战是将[快速子域扫描器](https://example.com/fast_scanner)与这个组合的`domain_info_extractor.py`脚本合并，创建一个强大的脚本，能够同时快速扫描子域并检索域名信息。

## IP地理位置定位

在信息安全领域，用于信息收集的IP地理位置定位是一项非常常见的任务。它用于收集有关访问系统用户的信息，例如国家、城市、地址，甚至可能是经纬度。

在本节中，我们将使用Python执行IP地理位置定位。执行此类任务的方法有很多，但最常见的是使用[IPinfo服务](https://ipinfo.io)。

如果你想跟随操作，你应该前往IPinfo注册一个账户。值得注意的是，该服务的免费版本每月限于50,000次请求，这对我们来说绰绰有余。注册后，你会进入仪表板并获取你的访问令牌。

要在Python中使用`ipinfo.io`，我们首先需要安装其包装器：

```
$ pip install ipinfo
```

打开一个新的Python文件`get_ip_info.py`并添加以下代码：

```python
import ipinfo
import sys

### 从命令行获取IP地址
try:
    ip_address = sys.argv[1]
except IndexError:
    ip_address = None

### ipinfo.io的访问令牌
access_token = '<put_your_access_token_here>'

### 使用访问令牌创建客户端对象
handler = ipinfo.getHandler(access_token)

### 获取IP信息
details = handler.getDetails(ip_address)

### 打印IP信息
for key, value in details.all.items():
    print(f"{key}: {value}")
```

非常简单，我们用访问令牌创建处理程序，然后使用`getDetails()`方法获取IP地址的位置。确保将`access_token`替换为你在仪表板中找到的访问令牌。

让我们在示例上运行它：

```
$ python get_ip_info.py 43.250.192.0
ip: 43.250.192.0
city: Singapore
region: Singapore
country: SG
loc: 1.2897,103.8501
org: AS16509 Amazon.com, Inc.
postal: 018989
timezone: Asia/Singapore
country_name: Singapore
latitude: 1.2897
longitude: 103.8501
```

如果你不传递任何IP地址，脚本将使用运行它的计算机的IP地址。如果你想从远程机器运行脚本，这很有用。

太棒了！你现在学会了如何使用IPinfo.io服务在Python中执行IP地理位置定位。

## 端口扫描

端口扫描是一种确定网络设备上哪些端口是开放的方法，无论是服务器、路由器还是普通计算机。端口扫描器只是一个设计用于探测主机开放端口的脚本或程序。

在本节中，你将使用Python的socket库制作自己的端口扫描器。这个简单端口扫描器背后的基本思想是尝试通过一系列端口连接到特定主机（网站、服务器或任何连接到互联网/网络的设备）。如果成功建立了连接，则端口是开放的。

例如，当你访问一个网站时，你已经在端口80上与它建立了连接。类似地，这个脚本将尝试连接到主机，但在多个端口上。这些工具对黑客和渗透测试人员很有用，所以不要在未经许可测试的主机上使用此工具！

### 简单端口扫描器

让我们从一个简单的Python端口扫描器版本开始。我们将在脚本中以彩色打印，安装`colorama`：

```
$ pip install colorama
```

打开一个新的Python文件并将其命名为`port_scanner.py`：

```python
import socket  # 用于连接
from colorama import init, Fore
#### 一些颜色
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX
```

`socket`模块提供套接字操作、用于网络相关任务的函数等。它们在互联网上广泛使用，因为它们是连接到任何网络的任何连接的基础。任何网络通信都经过套接字。更多细节请参见[官方Python文档](https://docs.python.org/3/library/socket.html)。

让我们定义负责确定端口是否开放的函数：

```python
def is_port_open(host, port):
    """确定`host`是否开放了`port`"""
    # 创建一个新的套接字
    s = socket.socket()
```



try:
    # 尝试使用该端口连接主机
    s.connect((host, port))
    # 如果想要更快一点（精度稍低），可以设置超时时间
    s.settimeout(0.2)
except:
    # 无法连接，端口是关闭的
    # 返回 false
    return False
else:
    # 连接建立成功，端口是开放的！
    return True

`s.connect((host, port))` 函数尝试使用（主机，端口）元组将套接字连接到远程地址；当无法连接到该主机时，它会引发一个异常，这就是我们将那行代码包裹在 try-except 块中的原因，这样每当引发异常时，就表明端口是关闭的，否则就是开放的。

现在，让我们使用上面的函数，遍历一系列端口：

```
#### 从用户获取主机
host = input("Enter the host:")
#### 遍历端口，从 1 到 1024
for port in range(1, 1025):
    if is_port_open(host, port):
        print(f"{GREEN}[+] {host}:{port} is open{RESET}")
    else:
        print(f"{GRAY}[!] {host}:{port} is closed{RESET}", end="\r")
```

上述代码将扫描从 1 到 1024 的端口，如果你想，也可以将范围更改为 65535（最大可能的端口号），但那样会花费更长的时间来完成。你运行脚本时会立即注意到它相对较慢。如果设置大约 200 毫秒的超时时间（使用 `settimeout(0.2)` 方法），我们可以解决这个问题。然而，这可能会降低侦察的准确性，尤其是在你的延迟相当高的情况下。因此，我们需要一种更好的方法来加速这个过程。

### 快速端口扫描器

现在，让我们将简单的端口扫描器提升到一个更高的水平。在本节中，我们将编写一个线程化的端口扫描器，它可以同时扫描 200 个或更多的端口。

打开一个名为 `fast_port_scanner.py` 的新 Python 文件并跟着做。以下代码是我们之前看到的同一个函数，它负责扫描单个端口。由于我们使用了线程，我们需要使用一个锁，以便一次只有一个线程可以打印。否则，我们会打乱输出，无法读取任何有用的信息：

```
import argparse
import socket  # for connecting
from colorama import init, Fore
from threading import Thread, Lock
from queue import Queue
#### some colors
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX
#### number of threads, feel free to tune this parameter as you wish
N_THREADS = 200
#### thread queue
q = Queue()
print_lock = Lock()

def port_scan(port):
    """Scan a port on the global variable `host`"""
    try:
        s = socket.socket()
        s.connect((host, port))
    except:
        with print_lock:
            print(f"{GRAY}{host:15}:{port:5} is closed {RESET}", end='\r')
    else:
        with print_lock:
            print(f"{GREEN}{host:15}:{port:5} is open {RESET}")
    finally:
        s.close()
```

所以这次，函数不返回任何东西；我们只想打印端口是否开放（当然，你也可以修改它）。我们使用了内置 `queue` 模块中的 `Queue()` 类，它将帮助我们消费端口，下面的两个函数负责生产并将端口号填充到队列中，然后使用线程来消费它们：

```
def scan_thread():
    global q
    while True:
        # get the port number from the queue
        worker = q.get()
        # scan that port number
        port_scan(worker)
        # tells the queue that the scanning for that port
        # is done
        q.task_done()

def main(host, ports):
    global q
    for t in range(N_THREADS):
        # for each thread, start it
        t = Thread(target=scan_thread)
        # when we set daemon to true, that thread will end when
        # the main thread ends
        t.daemon = True
        # start the daemon thread
        t.start()
    for worker in ports:
        # for each port, put that port into the queue
        # to start scanning
        q.put(worker)
    # wait the threads ( port scanners ) to finish
    q.join()
```

`scan_thread()` 函数的工作是获取端口号，扫描它，并将其添加到已完成的任务中，而 `main()` 函数负责用端口号填充队列，并生成 `N_THREADS` 个线程来消费它们。

请注意，`q.get()` 会阻塞，直到队列中有一个项目可用。`q.put()` 将一个项目放入队列，而 `q.join()` 等待所有守护线程完成（即，直到队列为空）。

最后，让我们做一个简单的参数解析器，这样我们就可以从命令行传递主机和端口号范围：

```
if __name__ == "__main__":
    # parse some parameters passed
    parser = argparse.ArgumentParser(description="Fast port scanner")
    parser.add_argument("host", help="Host to scan.")
    parser.add_argument("--ports", "-p", dest="port_range", default="1-65535", help="Port range to scan, default is 1-65535 (all ports)")
    args = parser.parse_args()
    host, port_range = args.host, args.port_range
    start_port, end_port = port_range.split("-")
    start_port, end_port = int(start_port), int(end_port)
    ports = [p for p in range(start_port, end_port)]
    main(host, ports)
```

这是我尝试扫描我的家庭路由器时的截图：

![](img/d89b71af8e0203e42caafc5fced6524e_23_0.png)

太棒了！它在不到 2 秒的时间内完成了 5000 个端口的扫描！你可以使用默认范围（1 到 65535），这将需要几秒钟到几分钟的时间来完成。

如果你看到你的扫描器卡在一个端口上，那就意味着你需要减少线程数量。如果你探测的服务器有很高的延迟（ping 高），你应该将 `N_THREADS` 减少到 100、50 甚至更低；试着试验一下这个参数。

端口扫描在很多情况下被证明是有用的。授权的渗透测试人员可以使用此工具来查看哪些端口是开放的，揭示防火墙等潜在安全设备的存在，并测试网络安全性和机器的强度。

对于寻求弱点以获取目标机器访问权限的黑客来说，它也是一种流行的侦察工具。大多数渗透测试人员经常使用 Nmap 来扫描端口，因为它不仅提供端口扫描，还显示正在运行的服务和操作系统，以及更多高级技术。在下一节中，我们将使用 Nmap 及其 Python 封装器进行高级端口扫描。

### 使用 Nmap 进行端口扫描

在本节中，我们将制作一个使用 Nmap 工具扫描端口、显示特定端口上运行的服务等的 Python 脚本。首先，你必须先安装 Nmap 程序，你可以从[这里](here)下载。根据你的操作系统下载文件。如果你使用的是 Kali Linux，你不需要安装它，因为它已经预装在你的机器上了。我个人在 Windows 上安装没有任何问题。只需确保随附安装 <u>Npcap</u>。

一旦你安装了 Nmap，就安装 Python 封装器：

```
$ pip install python-nmap
```

打开一个名为 `nmap_port_scanner.py` 的新 Python 文件并导入以下内容：

```
import nmap, sys
```

我们将使用内置的 <u>sys 模块</u>从命令行获取主机：

```
#### get the target host(s) from the command-line arguments
target = sys.argv[1]
```

接下来，让我们初始化 Nmap 端口扫描器并开始扫描目标：

```
#### initialize the Nmap port scanner
nm = nmap.PortScanner()
print("[*] Scanning...")
#### scanning my router
nm.scan(target)
```

扫描完成后，我们打印一些扫描统计信息和使用 Nmap 命令的等效命令：

```
#### get scan statistics
scan_stats = nm.scanstats()
print(f"[{scan_stats['timestr']}] Elapsed: {scan_stats['elapsed']}s " \
      f"Up hosts: {scan_stats['uphosts']}   Down hosts: {scan_stats['downhosts']}   " \
      f"Total hosts: {scan_stats['totalhosts']}")
equivalent_commandline = nm.command_line()
print(f"[*] Equivalent command: {equivalent_commandline}")
```

对于每个扫描过的主机，我们提取主机名、IP 和 MAC 地址，以及供应商详情。

```
#### get host name
hostname = nm[host].hostname()
#### get the addresses
addresses = nm[host].get("addresses")
#### get the IPv4
ipv4 = addresses.get("ipv4")
#### get the MAC address of this host
mac_address = addresses.get("mac")
#### extract the vendor if available
vendor = nm[host].get("vendor")
```

现在让我们获取 TCP 和 UDP 的开放端口：

```
#### get the open TCP ports
open_tcp_ports = nm[host].all_tcp()
#### get the open UDP ports
open_udp_ports = nm[host].all_udp()
#### print details
print("=" * 30, host, "=" * 30)
print(f"Hostname: {hostname} IPv4: {ipv4} MAC: {mac_address}")
print(f"Vendor: {vendor}")
if open_tcp_ports or open_udp_ports:
    print("-" * 30, "Ports Open", "-" * 30)
    for tcp_port in open_tcp_ports:
        # get all the details available for the port
        port_details = nm[host].tcp(tcp_port)
        port_state = port_details.get("state")
        port_up_reason = port_details.get("reason")
        port_service_name = port_details.get("name")
        port_product_name = port_details.get("product")
        port_product_version = port_details.get("version")
        port_extrainfo = port_details.get("extrainfo")
        port_cpe = port_details.get("cpe")
        print(f"  TCP Port: {tcp_port}  Status: {port_state}  Reason: {port_up_reason}")
        print(f"  Service: {port_service_name}  Product: {port_product_name}  Version: {port_product_version}")
```



很好，我们可以简单地通过 `all_tcp()` 方法获取 TCP 开放端口。之后，我们遍历所有开放端口并打印各种信息，例如使用的服务及其版本等等。对于 UDP 端口，你也可以做同样的事情。

以下是在扫描我的家庭网络时的输出样本：

```
[*] Scanning...
[Wed Jul 20 17:04:28 2022] Elapsed : 198.11s Up hosts : 4
Down hosts : 252  Total hosts : 256
[*] Equivalent command : nmap -oX - -sV 192.168.1.1/24
============================ 192.168.1.1 ============================
Hostname :  IPv4 : 192.168.1.1  MAC : 68:FF:7B:B7:83:BE
Vendor : { '68:FF:7B:B7:83:BE' : 'Tp-link Technologies' }
--- Ports Open ---
TCP Port : 21  Status : open  Reason : syn-ack
Service : ftp  Product : vsftpd  Version : 2.0.8 or later
Extra info :  CPE : cpe:/a:vsftpd:vsftpd
---
TCP Port : 22  Status : open  Reason : syn-ack
Service : ssh  Product : Dropbear sshd  Version : 2012.55
Extra info : protocol 2.0  CPE : cpe:/o:linux:linux_kernel
---
TCP Port : 23  Status : open  Reason : syn-ack
Service : telnet  Product :  Version : 
Extra info :  CPE : 
---
TCP Port : 53  Status : open  Reason : syn-ack
Service : domain  Product : dnsmasq  Version : 2.67
Extra info :  CPE : cpe:/a:thekelleys:dnsmasq:2.67
---
TCP Port : 80  Status : open  Reason : syn-ack
Service : http  Product :  Version : 
Extra info : CPE :
---
TCP Port : 139 Status : open Reason : syn-ack
Service : netbios-ssn Product : Samba smbd Version : 3.X - 4.X
Extra info : workgroup : WORKGROUP CPE : cpe:/a:samba:samba
---
TCP Port : 445 Status : open Reason : syn-ack
Service : netbios-ssn Product : Samba smbd Version : 3.X - 4.X
Extra info : workgroup : WORKGROUP CPE : cpe:/a:samba:samba
---
TCP Port : 1900 Status : open Reason : syn-ack
Service : upnp Product : Portable SDK for UPnP devices
Version : 1.6.19
Extra info : Linux 3.4.11-rt19; UPnP 1.0 CPE : cpe:/o:linux:linux_kernel:3.4.11-rt19
---
TCP Port : 8200 Status : open Reason : syn-ack
Service : upnp Product : MiniDLNA Version : 1.1.4
Extra info : Linux 2.6.32-71.el6.i686; DLNADOC 1.50; UPnP 1.0
CPE : cpe:/o:linux:linux_kernel:2.6.32
---
TCP Port : 20005 Status : open Reason : syn-ack
Service : btx Product : Version :
Extra info : CPE :
---
========================= 192.168.1.103 =========================
Hostname : oldpc.me IPv4 : 192.168.1.103 MAC : CA:F7:0A:7E:84:7D
Vendor : {}
========================= 192.168.1.106 =========================
Hostname : IPv4 : 192.168.1.106 MAC : 04:A2:22:95:7A:C0
Vendor : { '04:A2:22:95:7A:C0' : 'Arcadyan' }
========================= 192.168.1.109 =========================
Hostname : IPv4 : 192.168.1.109 MAC : None
Vendor : {}
--- Ports Open ---

TCP Port : 135  Status : open  Reason : syn-ack
Service : msrpc  Product : Microsoft Windows RPC  Version : 
Extra info :  CPE : cpe:/o:microsoft:windows

TCP Port : 139  Status : open  Reason : syn-ack
Service : netbios-ssn  Product : Microsoft Windows netbios-ssn
Version : 
Extra info :  CPE : cpe:/o:microsoft:windows

TCP Port : 5432  Status : open  Reason : syn-ack
Service : postgresql  Product : PostgreSQL DB  Version : 9.6.0
or later
Extra info :  CPE : cpe:/a:postgresql:postgresql
```

例如，我的家庭路由器有很多可以提取的信息，它开放了 FTP 端口，使用的是 vsftpd 2.0.8 或更高版本。它还在端口 1900 上使用了 Dropbear sshd 2012.55 版本，或 Portable SDK for UPnP devices 1.6.19 版本，以及其他各种端口。

对于已连接的设备，共检测到 3 台机器，我们能够获取其中大多数设备的 IP 和 MAC 地址，我们甚至发现 192.168.1.109 上有一个 PostgreSQL 服务器在监听 5432 端口。

好了！接下来有很多事情可以做。其中之一是尝试 Nmap 端口扫描器的异步版本。我鼓励你查阅 python-nmap 的官方文档以获取详细信息。

## 总结

在这本小书中，我们完成了一项出色的工作，制作了你可以在信息收集阶段使用的有价值工具。我们首先使用 WHOIS 数据库和 DNS 枚举来提取有关域名的信息，然后构建了一个简单的子域名扫描器。接下来，我们创建了一个可用于提取有关 IP 地址地理位置信息的工具。最后，我们制作了三个用于端口扫描的脚本；第一个是简单的端口扫描器，第二个是多线程端口扫描器，第三个是基于 Nmap 的端口扫描器，它不仅扫描端口，还扫描这些端口上运行服务的各种信息。
