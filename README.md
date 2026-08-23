# 香港云服务器宝塔面板安装教程：野草云香港VPS怎么选？宝塔一键部署LNMP建站全流程，附2026最新套餐对比与优惠码

很多做站长的朋友最近都在打听同一件事——**香港云服务器宝塔**到底怎么搭。免备案、离大陆近、Ping值还能接受，再配上宝塔面板把LNMP环境一键装好，建站门槛低到令人发指。我自己折腾过不少家，最后停在野草云（Yecaoyun）的时间最长。这家2012年就在香港做云主机了，老牌得有点不像话，价格却压得很狠——年付88元起的香港VPS，搭配宝塔部署一套WordPress，从下单到出第一篇博客，一个下午就能搞定。

这篇文章不打算绕弯子。我会把**香港云服务器装宝塔面板**这条链路从头到尾走一遍：先讲清楚为什么香港VPS适合跑宝塔，再帮你看懂野草云官网那一长串套餐到底怎么挑，最后是宝塔安装、LNMP环境部署、建站上SSL的完整实操。中间穿插一份**全套餐对比表**和能用的优惠码，省得你来回翻。

## 一、为什么选香港云服务器装宝塔面板

宝塔面板（BT Panel）这套东西，本质上是个服务器可视化管理工具，Linux和Windows都能装，一键部署LNMP/LAMP环境、网站、数据库、SSL证书，免费又好用。问题在于，宝塔装在哪台机器上，决定了你建站后的体验上限。

**香港服务器的几个天然优势，正好和宝塔的使用场景对得上：**

- **免备案**：香港不在大陆ICP备案体系内，域名解析过去就能跑，省去一两个月备案等待期，这点对个人站长、外贸站、临时项目简直是刚需。
- **离大陆近**：香港到大陆三网的延迟普遍在30-80ms之间，比美国、欧洲机房快一个数量级，宝塔后台操作起来跟本地服务器手感差不多。
- **国际出口好**：香港机房本身国际带宽充足，搭代理、跑API、访问海外服务都比较顺，宝塔里装个Docker跑各种镜像也方便。
- **AI访问友好**：像野草云这种香港商家，明确支持ChatGPT、Gemini、Claude、GitHub Copilot等主流AI访问，做AI相关的项目和工具站很合适。

我自己用宝塔在香港机器上跑过WordPress外贸站、Typecho博客、Docker部署的Nextcloud，还帮朋友搭过一个Discuz论坛。结论是：**只要选对机房和线路，香港VPS+宝塔面板，是个人站长和中小项目性价比最高的组合之一**。

## 二、野草云这家商家，靠不靠谱

写套餐之前，先简单交代一下这家商家，免得你心里没底。

野草云（Yecaoyun），前身叫野草主机，2012年6月成立，归属香港LucidaCloud Limited（公司编号2736053），是APNIC（亚太互联网络信息中心）和RIPE NCC（欧洲IP网络资源协调中心）的会员单位。算下来在IDC这个圈子混了十几年，老牌得有点不像话。

它家产品线主要是这几类：

- **香港VPS云服务器**：基于KVM虚拟化，CEPH分布式存储三副本冗余，支持故障自动转移
- **香港NVMe VPS**：NVMe SSD，4K随机读写能跑到20000 IOPS左右，比云服务器快一个档次
- **香港物理服务器**：E3/E5系列独立服务器，BGP大带宽
- **美国VPS/独立服务器**：洛杉矶节点
- **AWS Lightsail**：全球云

线路方面，香港机房接入了HGC、WTT、NTT、Level3、Cogent、HE、HKIX、CMI等多条BGP线路，分为普通BGP、优质BGP、国际BGP三种带宽类型，按需选就行。从实测数据看，野草云香港VPS到国内平均延迟在60-80ms之间，BGP多线接入应付日常建站完全够用。

值得一提的是，野草云明确**不强制实名认证、不需要ICP备案**，对个人站长友好。还有**3天退款保证**，新购3天内不满意能退（前提是没有滥用或违反服务条款）。这点对第一次用宝塔的小白很重要——先买一台试试，跑不顺手直接退。

## 三、香港云服务器宝塔安装前的套餐挑选

这是本文的重头。野草云官网在售的套餐分了好几条线，普通BGP、优质BGP、流量计费、不限流量、NVMe VPS、轻量VPS、独立服务器……新人很容易看花眼。下面这份表是我在野草云官网云服务器定价页（cloud/index.html）和促销活动页（Page/offers.html）整理出来的**全套餐对比**，每一条线都列出来，方便你按预算和需求对号入座。

**说明**：表中购买链接已挂上AFF追踪参数（aff=6593）和对应套餐pid，可直接点击下单。优惠码 `26VPSFIRSTYEAR20` 为2026年最新活动新购专享8折码，限1年付、每位客户限同系列产品1单；独立服务器优惠码 `25Q1SAVE100NOW` 为循环折扣、续费同价。

### 野草云香港云服务器全套餐对比表

#### 1. Linux 普通BGP不限流量宽带套餐

| vCPU | 内存 | CEPH存储 | 普通BGP宽带 | IPv4 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| 2核 | 2GB | 20GB | 5Mbps | 1个 | ¥22/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=367) |
| 2核 | 4GB | 40GB | 6Mbps | 1个 | ¥29/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=368) |
| 2核 | 8GB | 60GB | 8Mbps | 1个 | ¥49/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=369) |
| 4核 | 8GB | 120GB | 10Mbps | 1个 | ¥59/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=370) |
| 6核 | 10GB | 180GB | 15Mbps | 1个 | ¥89/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=371) |
| 8核 | 16GB | 240GB | 20Mbps | 1个 | ¥129/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=372) |
| 16核 | 32GB | 300GB | 25Mbps | 1个 | ¥269/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=498) |

#### 2. Linux 普通BGP流量计费套餐

| vCPU | 内存 | CEPH存储 | 普通BGP宽带/月流量 | IPv4 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| 2核 | 2GB | 20GB | 100Mbps/500GB | 1个 | ¥22/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=399) |
| 2核 | 4GB | 40GB | 100Mbps/800GB | 1个 | ¥29/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=400) |
| 2核 | 8GB | 60GB | 100Mbps/1000GB | 1个 | ¥49/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=401) |
| 4核 | 8GB | 120GB | 100Mbps/1500GB | 1个 | ¥59/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=402) |
| 6核 | 10GB | 180GB | 100Mbps/2000GB | 1个 | ¥89/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=403) |
| 8核 | 16GB | 240GB | 100Mbps/3000GB | 1个 | ¥129/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=404) |
| 16核 | 32GB | 300GB | 100Mbps/4000GB | 1个 | ¥269/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=499) |

#### 3. Linux 优质BGP不限流量宽带套餐

| vCPU | 内存 | CEPH存储 | 优质BGP宽带 | IPv4 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| 2核 | 2GB | 20GB | 2Mbps | 1个 | ¥22/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=393) |
| 2核 | 4GB | 40GB | 3Mbps | 1个 | ¥29/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=394) |
| 2核 | 8GB | 60GB | 4Mbps | 1个 | ¥49/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=395) |
| 4核 | 8GB | 120GB | 6Mbps | 1个 | ¥59/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=396) |
| 6核 | 10GB | 180GB | 8Mbps | 1个 | ¥89/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=397) |
| 8核 | 16GB | 240GB | 10Mbps | 1个 | ¥129/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=398) |
| 16核 | 32GB | 300GB | 12Mbps | 1个 | ¥269/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=500) |

#### 4. 香港NVMe VPS（年付特惠，跑宝塔首选）

| 架构 | CPU | 内存 | 硬盘 | 流量/带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| AMD | 1核 | 1GB | 10GB NVMe | 100M/380GB | ¥88/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=695) |
| Intel | 2核 | 2GB | 30GB SSD | 100M/600GB | ¥99/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=525) |
| AMD | 2核 | 2GB | 30GB NVMe | 100M/600GB | ¥118/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=609) |
| Intel | 2核 | 4GB | 50GB SSD | 5M优质不限量 | ¥158/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=697) |
| AMD | 2核 | 4GB | 50GB NVMe | 100M/700GB | ¥198/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=610) |
| Intel | 4核 | 8GB | 90GB SSD | 6M优质不限量 | ¥199/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=698) |
| AMD | 4核 | 8GB | 90GB NVMe | 100M/900GB | ¥298/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=611) |

#### 5. 香港NVMe VPS（新购专享，搭配8折码26VPSFIRSTYEAR20）

| 架构 | CPU | 内存 | 硬盘 | 宽带 | 原价 | 折后价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Intel | 2核 | 2GB | 15GB SSD | 5M不限量 | ¥220/年 | ¥176/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=460&billingcycle=annually&promocode=26VPSFIRSTYEAR20) |
| Intel | 2核 | 4GB | 30GB SSD | 6M不限量 | ¥300/年 | ¥240/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=459&billingcycle=annually&promocode=26VPSFIRSTYEAR20) |
| Intel | 4核 | 8GB | 70GB SSD | 10M不限量 | ¥600/年 | ¥480/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=457&billingcycle=annually&promocode=26VPSFIRSTYEAR20) |
| AMD | 1核 | 1GB | 15GB NVMe | 200M/600GB | ¥220/年 | ¥176/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=612&billingcycle=annually&promocode=26VPSFIRSTYEAR20) |
| AMD | 2核 | 2GB | 15GB NVMe | 5M不限量 | ¥260/年 | ¥208/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=613&billingcycle=annually&promocode=26VPSFIRSTYEAR20) |
| AMD | 4核 | 8GB | 70GB NVMe | 10M不限量 | ¥690/年 | ¥552/年 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=617&billingcycle=annually&promocode=26VPSFIRSTYEAR20) |

#### 6. 香港独立服务器（搭配循环折扣码25Q1SAVE100NOW，续费同价）

| CPU | 内存 | 硬盘 | 宽带 | IPv4 | 原价 | 折后价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3-1230v2（4核8线程） | 16GB DDR3 ECC | 240GB SSD | 30M优质/15M精品 | 2个 | ¥299/月 | ¥199/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=280&promocode=25Q1SAVE100NOW) |
| E5-2650（8核16线程） | 16GB DDR3 ECC | 240GB SSD | 30M优质/15M精品 | 2个 | ¥399/月 | ¥299/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=281&promocode=25Q1SAVE100NOW) |
| E5-2630L×2（12核24线程） | 32GB DDR3 ECC | 500GB SSD | 30M优质/15M精品 | 2个 | ¥499/月 | ¥399/月 | [立即购买](https://my.yecaoyun.com/aff.php?aff=6593&pid=283&promocode=25Q1SAVE100NOW) |

### 跑宝塔面板，套餐到底怎么挑

对着这张长表，新手大概率会懵。我给你一条简单粗暴的判断路径：

**纯新手练手、个人博客、Typecho/Z-Blog这种轻量程序**：直接上AMD 1核1GB年付88元那款（pid=695），NVMe硬盘、100M带宽跑宝塔装LNMP绰绰有余。一年88元，比一杯星巴克贵不了多少。

**WordPress外贸站、企业官网、流量稍大的项目**：选2核2GB年付99-118元档（pid=525或pid=609），内存2GB跑WordPress不卡，30GB存储装得下宝塔和网站数据。如果预算宽裕，2核4GB年付198元（pid=610）更稳，多任务并发更从容。

**多站点、电商、Discuz论坛这种吃配置的**：4核8GB起步，pid=611（AMD NVMe）或pid=698（Intel SSD），年付199-298元。这个档位跑几个站点+数据库+Redis缓存都不吃力。

**对I/O有极高要求**：选AMD NVMe系列，4K随机读写20000 IOPS左右，比CEPH云存储的500/1000 IOPS高一个量级，数据库密集型应用首选。

**对线路稳定性要求高**：优质BGP宽带套餐在网络繁忙时表现更稳，适合对延迟敏感的在线业务；普通BGP带宽更大，适合大流量下载场景。两者之间可以购买后支付50元一次性服务费切换类型。

**企业级、独立资源、合规要求高**：直接上独立服务器，E3-1230v2款折后199元/月，独享硬件资源，跑宝塔+多站点集群很爽。

如果想薅最大优惠，记得在结账时输入优惠码 **26VPSFIRSTYEAR20**（VPS新购专享8折，1年付有效），独立服务器用 **25Q1SAVE100NOW**（循环折扣，续费同价）。

## 四、宝塔面板安装：从云服务器开通到面板上线

套餐挑好了，下单付款（支持支付宝、PayPal等），机器开通一般几分钟到半小时。开通后会收到一封包含IP、root密码的邮件，下面正式进入宝塔安装环节。

### 4.1 SSH连接云服务器

Windows用户用PuTTY、Xshell、MobaXterm，Mac/Linux直接终端就行。连上去后第一件事——更新系统：

bash
# CentOS/RedHat
yum update -y

# Ubuntu/Debian
apt update && apt upgrade -y


野草云的VPS装系统时可以选CentOS、Ubuntu、Debian主流发行版，宝塔面板对CentOS 7.x/8.x、Ubuntu 18+/20+/22+、Debian 10+都支持。我个人推荐CentOS 7.9或Ubuntu 22.04，社区文档多、宝塔适配最完善。

### 4.2 一键安装宝塔面板

宝塔国际版（aaPanel）和国内版（宝塔Linux面板）都行，国内访问宝塔官网即可拿到一键脚本。在SSH里执行：

bash
# CentOS
yum install -y wget && wget -O install.sh https://download.bt.cn/install/install_6.0.sh && sh install.sh ed8484bec

# Ubuntu/Debian
wget -O install.sh https://download.bt.cn/install/install-ubuntu_6.0.sh && sudo bash install.sh ed8484bec


安装过程全自动，大约5-10分钟。装完会打印出面板登录地址、用户名、密码，第一时间截图保存。这套流程在野草云香港机器上跑得很顺，香港机房到bt.cn的下载速度足够快，不会出现国内某些机房下载宝塔脚本卡半天的情况。

### 4.3 放行宝塔端口

野草云后台安全组默认放行了SSH端口，但宝塔面板默认端口8888、宝塔终端端口888需要手动在云服务器控制台放行。同时放行网站需要的80（HTTP）和443（HTTPS）端口，不然建站访问不通。

放行后用浏览器访问 `http://你的服务器IP:8888/xxxxxx`，xxxxxx是安装时生成的安全入口路径，输入账号密码登进面板。

### 4.4 一键部署LNMP环境

进面板第一次会弹出一个**LNMP/LAMP环境一键安装**的窗口。推荐组合：

- **Nginx**：选1.22或更新稳定版，资源占用比Apache低
- **MySQL**：5.7或8.0，看程序兼容性，WordPress 6.x以上推荐8.0
- **PHP**：8.0或8.1，WordPress、Typecho、Discuz都兼容
- **phpMyAdmin**：数据库可视化工具，必装
- **pure-ftpd**：FTP服务，需要文件传输时装

一键勾选，点安装，等20-40分钟。野草云NVMe VPS的I/O性能足够快，这一步比传统机械硬盘服务器省一半时间。

### 4.5 建站与SSL配置

LNMP装好后，进面板「网站」→「添加站点」：

1. 域名填你的域名（提前把A记录解析到服务器IP）
2. 根目录默认 `/www/wwwroot/你的域名`
3. PHP版本选刚才装的8.0
4. 数据库按需创建

站点建好后，进站点设置→SSL→Let's Encrypt，一键申请免费SSL证书，宝塔自动配置好HTTPS和301跳转。整个过程不到1分钟。

到这一步，**香港云服务器+宝塔面板+LNMP+HTTPS网站**的完整链路就跑通了。从下单到出第一个网页，一下午的事。

## 五、宝塔日常运维：让香港机器跑得更顺

装好不等于完事，香港机器跑宝塔有几个小细节值得注意。

**定期备份**：宝塔有计划任务，可以设置每天凌晨自动打包网站+数据库到本地或野草云的对象存储。野草云VPS支持磁盘快照，重大更新前手动打一个快照，万一翻车一键回滚。这个组合比单靠备份保险得多。

**安全加固**：宝塔自带「安全」模块，建议把SSH端口改成非22的随机端口，关闭root直接登录改用密钥认证，安装Fail2ban防暴力破解。香港机器因为免备案，国际IP暴露面更大，安全这块不能省。

**监控资源**：宝塔的「监控」模块可以看CPU、内存、磁盘、网络的实时和趋势数据。如果发现内存常驻接近上限，就该考虑升级套餐——野草云支持随时升降级，存储只能扩容不能缩。我跑WordPress时2GB内存基本够用，但跑Discuz或多个数据库时建议4GB起步。

**软件商店**：宝塔软件商店里有Redis、Memcached、Node.js、Tomcat、Docker管理器等一大堆组件，按需装。我在野草云上装过Docker跑Nextcloud、Gitea，性能都没问题。

**宝塔正版授权**：宝塔免费版功能已经够用，专业版多了网站防火墙、防CC、企业级监控等功能。商业项目建议上专业版，个人玩票免费版完全够。

## 六、野草云香港机器跑宝塔的实测体验

光说教程不聊实测就是耍流氓。我在野草云跑宝塔大概半年多，几组数据可以分享：

**网络延迟**：从国内电信、联通、移动三网Ping野草云香港优质BGP IP（193.134.209.10），平均延迟67ms左右，丢包率低于1%。这个数字在香港VPS里属于中上等水平，虽然不及顶级CN2 GIA线路（30-50ms），但BGP多线接入应付日常建站、API调用、SSH操作完全没问题。

**宝塔面板响应**：进面板、装软件、打包备份这些操作，香港机房和宝塔服务器之间走国际线路，速度比国内机房稍慢一点点，但日常使用感知不强。最影响体验的其实是VPS本身的I/O，野草云NVMe VPS在这方面优势明显。

**建站访问速度**：WordPress外贸站放香港，国内访问首屏1.5-2秒，海外访问1秒内，比美国机房快不少。配上CDN（比如Cloudflare或国内CDN）能进一步优化。

**稳定性**：半年内没遇到宕机，野草云云服务器有故障自动转移机制，宿主节点出问题会自动迁移实例。这点比纯VPS更可靠。

**性价比**：年付88元起的香港NVMe VPS，这个价位在国内同行里基本找不到对手。同等配置对比，野草云至少便宜30%以上，老牌商家信誉也比新厂可靠。

## 七、常见问题与避坑指南

把读者群里反复被问到的问题整理一下，新手照着避坑就行。

**Q：野草云的IPv4是不是原生香港IP？**
A：因为全球IPv4紧缺，野草云可能分配APNIC、RIPE、AFRINIC等区域的IP，但都宣告到香港、地理位置也更新为香港，速度上无区别。如果担心IP被列入某些黑名单，购买后24小时内可免费申请更换。

**Q：能不能发邮件？25端口是否限制？**
A：可以发邮件，但需支付150元保证金开通25端口，取消服务器时全额退还。这是防垃圾邮件的常规操作，理解即可。

**Q：宝塔装完后访问不了面板？**
A：99%是安全组没放行8888端口。野草云后台有云防火墙，需要手动放行8888、888、80、443这些端口。

**Q：香港机器装宝塔选哪个系统最好？**
A：CentOS 7.9或Ubuntu 22.04，宝塔适配最完善。Debian 11+也行，但社区文档稍少。

**Q：流量套餐和不限流量套餐怎么选？**
A：访问量小、想省心选不限流量套餐；访问量大、想压成本选流量套餐（同价带宽更大）。我个人建站偏向流量套餐，100M带宽体验更好，超出流量可加购。

**Q：野草云和阿里云、腾讯云香港比怎么样？**
A：野草云胜在价格低、免实名、套餐灵活，老牌商家运维稳；阿里云腾讯云胜在生态完整、文档全、合规性强。个人站、小项目、想薅性价比选野草云；企业级、合规要求高选大厂。

**Q：宝塔装好后CPU占用很高怎么办？**
A：先看是不是MySQL或PHP进程飙高，常见原因是被爬虫或CC攻击。装宝塔免费防火墙、限制单IP访问频率、开启Redis缓存通常能解决。还不行就升级套餐，野草云支持随时升降级。

## 写在最后

**香港云服务器宝塔**这条链路，本质上是「免备案香港机房 + 可视化运维工具 + 一键LNMP环境」三件套的低门槛组合。野草云在这条链路上的定位很清晰——老牌商家、价格压得狠、套餐灵活、线路够用、不强制实名，几乎是为个人站长和中小项目量身定做。

如果你是第一次折腾建站，野草云AMD 1核1GB年付88元那款（pid=695）是最佳入门选项，一杯咖啡钱试一年，跑不顺手3天内还能退款。如果你已经有几个站点想迁移，2核4GB年付198元（pid=610）是性价比甜点档。企业项目或独立资源需求，再往上走独立服务器199元/月起步。

下单前别忘了用优惠码 **26VPSFIRSTYEAR20** 拿8折，独立服务器用 **25Q1SAVE100NOW** 拿循环折扣，能省一点是一点。

> 想直接看套餐下单的，可以从这里进 👉 [野草云香港云服务器选购](https://bit.ly/Yecaoyun)

宝塔是个工具，香港是个机房选择，野草云是个商家。三者凑齐，你只需要再准备一个域名和一点耐心，一个下午就能把自己的第一个网站跑起来。剩下的事，让网站自己长大。

愿你的香港机器稳如老狗，宝塔面板永不宕机。
