# ByteVirt 值得买吗：$66/年的 CN2 GIA 够用吗？Lite 和 Elite 差在哪？哪些人不建议买（附全系列套餐价格表）

值，条件是选对系列。国内访问优先看洛杉矶 CN2 GIA 的 512MB 年付 $66，折合每月 $5.50；预算再紧、只需要一台机器练手或做落地，香港 Lite 512MB 年付 $12 就够。买错的情况也很常见，最典型的是把 Lite 当回国线路买回去，用了两天才发现这条线根本没做中国大陆优化。

ByteVirt 2023 年成立，公司注册在美国密苏里州，实际运营团队是国人，面板、工单、Telegram 频道都是中文，支持支付宝，付款后几分钟就能开机。下面按线路、价格、实测、限制、场景分开讲，看完能直接决定买哪一档。

> **大多数人该买的是这一台**：VPS-512-KVM-CN2 GIA-LA，1 核 512MB / 15GB SSD / 500GB 流量 / 100Mbps，年付 $66。北京、上海、广州、成都三网 12 个节点回程全部走电信 CN2，第三方实测全国平均 163ms。它是 ByteVirt 全系里唯一有长周期第三方实测数据的机型，也是这条产品线上最不容易买错的一档。
>
> 👉 [查看洛杉矶 CN2 GIA 套餐当前价格](https://bytevirt.com/aff.php?aff=2324)

## 线路顺序要先搞清楚：CN2 GIA、Elite、China Optimized、Standard、Lite

这五档名字看着都像“优化”，实际差得远。按国内访问质量从高到低排：

| 档位 | 代表产品 | 线路特征 | 适合 |
| --- | --- | --- | --- |
| CN2 GIA | 洛杉矶 CN2 GIA | 三网回程走电信 CN2 GIA | 国内访客的网站、代理 |
| Elite | 洛杉矶 Elite | 官方口径为移动 CMIN2 + 联通 9929 | 想比 GIA 便宜、愿意自己验证 |
| China Optimized / Premium | 日本 Premium、新加坡 Premium | IIJ、NTT、4837 等优化路由 | 日本、东南亚方向业务 |
| Standard | 美国 / 日本 / 新加坡 KVM | 163 直连或 NTT，无特别优化 | 海外业务、不面向国内用户 |
| Lite | 香港、台湾、新加坡 Lite | 共享带宽，不做回国优化 | 练手、落地、跑脚本 |

Lite 是这份产品线里最容易买错的一档。香港 Lite 的 2 核 2GB 只要 $2.50/月，价格和 Elite 1GB 的 $5.50/月 差得不多，很容易以为捡到便宜。但 Lite 的定位是共享带宽、无回国优化，香港 Lite 的 IPv4 甚至显示为美国原生 IP，只有 IPv6 是香港原生，三网普通直连。它的作用是给你一个便宜的亚洲落地机，不是给国内用户访问的。

需要说明的另一点：洛杉矶产品线其实有四个系列，官方购买指南给出的层级是 CN2 GIA、Elite、Signature、China Optimized 依次区分。同为“洛杉矶”，China Optimized 的 512MB 半年付 $16.88、Signature 的 2GB 年付 $80，和 CN2 GIA 的 $66/年 不是一回事。只看机房位置判断快慢，是最常见的误判。

## 全系列套餐与价格

价格和库存随活动和批次变动，下面是核对到的公开报价，下单前请以结账页为准。

### 洛杉矶 CN2 GIA

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-CN2 GIA-LA | 1 核 / 512MB / 15GB SSD | 500GB @100Mbps | $66.00/年 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-CN2 GIA-LA | 1 核 / 1GB / 20GB SSD | 1TB @300Mbps | $12.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-CN2 GIA-LA | 2 核 / 2GB / 40GB SSD | 2TB @500Mbps | $24.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-3072-KVM-CN2 GIA-LA | 3 核 / 3GB / 60GB SSD | 3TB @500Mbps | $36.30/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-CN2 GIA-LA | 4 核 / 4GB / 100GB SSD | 4TB @500Mbps | $48.40/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G100G1T-CN2 GIA-LA | 4 核 / 8GB / 100GB SSD | 1TB @500Mbps | $27.50/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8C16G100G10T-CN2 GIA-LA | 8 核 / 16GB / 100GB SSD | 10TB @500Mbps | $242.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |

512MB 这一档只有年付，想月付只能从 1GB 档起。

### 洛杉矶 Elite

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-1024-KVM-Elite-LA | 1 核 / 1GB / 20GB SSD | 1TB @500Mbps | $5.50/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Elite-LA | 2 核 / 2GB / 40GB SSD | 2TB @800Mbps | $13.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |

Elite 的回程按站内口径是移动 CMIN2 加联通 9929 组合，但这一档没有公开的第三方实测。有渠道核对官方目录时看到 1GB 档标价 $8/月且显示缺货，与测评站记录的 $5.50/月 不一致，下单前务必在结账页确认价格和库存。

### 住宅 IP（香港 / 日本）

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-ISP-HK | 1 核 / 512MB / 15GB SSD | 500GB @500Mbps | $5.50/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-ISP-HK | 1 核 / 1GB / 20GB SSD | 1TB @500Mbps | $8.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-ISP-HK | 2 核 / 2GB / 40GB SSD | 2TB @500Mbps | $15.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-ISP-JP | 1 核 / 512MB / 15GB SSD | 500GB @300Mbps | $25.00/季 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-ISP-JP | 1 核 / 1GB / 20GB SSD | 1TB @300Mbps | $10.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |

### 日本

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-JP-KVM-DC3（东京 NTT） | 1 核 / 1GB / 10GB SSD | 750GB @500Mbps | $22.00/年 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-512-KVM-JP（DC1） | 1 核 / 512MB / 8GB NVMe RAID1 | 500GB @500Mbps | $16.88/年 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-1024-KVM-JP | 1 核 / 1GB / 10GB NVMe RAID1 | 750GB @500Mbps | $22.00/年 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-2048-KVM-JP | 2 核 / 2GB / 15GB NVMe RAID1 | 1TB @500Mbps | $8.00/季 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-2560-KVM-JP | 2 核 / 2.5GB / 20GB NVMe RAID1 | 1.5TB @500Mbps | $3.50/月 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-4096-KVM-JP | 2 核 / 4GB / 40GB NVMe RAID1 | 2TB @500Mbps | $6.00/月 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-8192-KVM-JP | 4 核 / 8GB / 60GB NVMe RAID1 | 2.5TB @800Mbps | $12.00/月 | [查看](https://bytevirt.com/store/vps-jp-kvm?aff=2324) |
| VPS-512-KVM-Premium-JP | 1 核 / 512MB / 15GB NVMe | 500GB @500Mbps | $16.88/半年 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Premium-JP | 1 核 / 1GB / 30GB NVMe | 1TB @800Mbps | $15.00/季 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Premium-JP | 2 核 / 2GB / 50GB NVMe | 1.5TB @1Gbps | $25.00/季 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Premium-JP | 2 核 / 4GB / 50GB NVMe | 2TB @1Gbps | $31.00/季 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-Premium-JP | 4 核 / 8GB / 50GB NVMe | 5TB @1Gbps | $25.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-KVM-Premium-JP | 8 核 / 16GB / 100GB NVMe | 10TB @1Gbps | $50.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |

日本这一堆里有个反直觉的地方：DC3（1GB / $22 年付）比 512MB 的标准款（$16.88 年付）只贵 5 美元，内存翻倍，还走 NTT 线路，联通 9929 家宽到上海约 38ms。同系列里它是最划算的一档。

### 新加坡 / 台湾

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-SG | 1 核 / 512MB / 8GB NVMe RAID1 | 500GB @500Mbps | $16.88/年 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-1024-KVM-SG | 1 核 / 1GB / 10GB NVMe RAID1 | 750GB @500Mbps | $22.00/年 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-2048-KVM-SG | 2 核 / 2GB / 20GB SSD | 1TB @500Mbps | $8.00/季 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-2560-KVM-SG | 2 核 / 2.5GB / 20GB NVMe RAID1 | 1.5TB @500Mbps | $3.50/月 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-4096-KVM-SG | 2 核 / 4GB / 40GB NVMe RAID1 | 2TB @500Mbps | $5.00/月 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-8192-KVM-SG | 4 核 / 8GB / 60GB NVMe | 2.5TB @800Mbps | $12.00/月 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-16384-KVM-SG | 8 核 / 16GB / 120GB NVMe | 5TB @1Gbps | $30.00/月 | [查看](https://bytevirt.com/store/vps-sg-kvm?aff=2324) |
| VPS-2048-KVM-Premium-SG | 2 核 / 2GB / 50GB NVMe | 1.5TB @1Gbps | $15.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-Lite-TW | 1 核 / 512MB / 10GB | 1TB @500Mbps | $11.00/半年 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Lite-TW | 1 核 / 1GB / 10GB | 2TB @800Mbps | $9.00/季 | [查看](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Lite-TW | 2 核 / 2GB / 20GB | 20TB @1Gbps | $25.00/月 | [查看](https://bytevirt.com/aff.php?aff=2324) |

### Lite 与土耳其

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-Lite-HK | 1 核 / 512MB / 5GB NVMe | 1.5TB @500Mbps | $12.00/年 | [查看](https://bytevirt.com/store/vps-hk-kvm?aff=2324) |
| VPS-1024-KVM-Lite-HK | 1 核 / 1GB / 10GB | 2.5TB @500Mbps | $6.00/季 | [查看](https://bytevirt.com/store/vps-hk-kvm?aff=2324) |
| VPS-2048-KVM-Lite-HK | 2 核 / 2GB / 20GB NVMe | 5TB @500Mbps | $2.50/月 | [查看](https://bytevirt.com/store/vps-hk-kvm?aff=2324) |
| VPS-4096-KVM-Lite-HK | 2 核 / 4GB / 40GB | 15TB @800Mbps | $10.00/月 | [查看](https://bytevirt.com/store/vps-hk-kvm?aff=2324) |
| VPS-4C8G-KVM-Lite-HK | 4 核 / 8GB / 60GB | 20TB @1Gbps | $20.00/月 | [查看](https://bytevirt.com/store/vps-hk-kvm?aff=2324) |
| VPS-512-KVM-TR | 1 核 / 512MB / 6GB SSD | 750GB @500Mbps | $14.00/年 | [查看](https://bytevirt.com/store/vps-tr-kvm?aff=2324) |
| VPS-1024-KVM-TR | 1 核 / 1GB / 12GB SSD | 1.5TB @500Mbps | $20.00/年起 | [查看](https://bytevirt.com/store/vps-tr-kvm?aff=2324) |

美国标准线路（VPS-US-KVM）的价格我不给具体数字。三份公开测评给出的报价互相打架，同为 4GB 档分别写成 $10/月、$4/月、$12/季，差了三倍，判断不出哪份是当前价。这个系列定位是普通 163/CMI/4837 直连，流量超出后限速 1Mbps，年付十几美元起，要买直接看结账页。

## 真实总成本：$66 一年和 $144 一年差在哪

这是最容易算漏的一笔账。

CN2 GIA 的 512MB 只有年付 $66，折合每月 $5.50。1GB 档是月付 $12，年化 $144。差价 $78，换来的是 512MB 额外内存、流量从 500GB 到 1TB、带宽从 100Mbps 到 300Mbps。

如果只跑一个代理、一个小博客、一个定时任务，512MB 够了。第三方实测里这台机器系统显示可用内存 454MB，跑单个轻量服务没问题。要装面板、数据库、Docker 多容器，512MB 会很紧张，那时候 $78 的差价不是浪费。

但如果你只是想先试试水，不想一次付一年，那 1GB 档的 $12/月 就是唯一的月付入口。这种情况下我的建议是先用一个月验证线路，跑通了再考虑要不要转年付。

👉 [$66 年付开通 512MB 那台 CN2 GIA](https://bytevirt.com/aff.php?aff=2324)

## 已核验的实测：洛杉矶 CN2 GIA 512MB

这部分数据来自第三方测评站自费购买的机器，不是本文作者的测试，测试时间为 2025 年 10 月 13 日和 2026 年 2 月 8 日两次。

回程是这台机器最值钱的地方。北京、上海、广州、成都三网共 12 个节点，两次测试全部走电信 CN2，结果一致。全国平均延迟 163ms，其中电信 157ms、联通 175ms、移动 158ms，最快的是上海电信 130ms。丢包约 0.5%，14 个节点里 12 个为 0%，成都腾讯云 1%，丽水移动 5%。到 2026 年 2 月 8 日已连续运行 120 天。

作为对照，同一测评站自购的美国普通线路 KVM，全国平均延迟约 194ms。另有社区口径称 CN2 GIA 24 小时平均约 190ms，与 163ms 的差异应来自测试时段和节点不同，两组数字并列看就行。

硬件是 AMD EPYC 7702P，sysbench 单核 1625，内存写入 5331.88 MiB/s，bench.sh 磁盘平均 953.7 MB/s，到苏州上传 379Mbps、下载 510Mbps。

流媒体和 AI 的检测结果（2025 年 10 月 13 日）：Netflix、Disney+、Prime Video 均为美区解锁，TVBAnywhere+ 可用；ChatGPT、Claude 可用，Gemini 不可用；YouTube Premium 和 Spotify 注册显示 No。IP 是原生 IP，ipapi 风险 0.05%，AbuseIPDB 0，但五个 IP 数据库都把它标为机房 IP，做 TikTok 得换住宅 IP 系列。

中国用户使用 AI 产品时，能否直连很关键；这台机器能稳定使用 ChatGPT 和 Claude，已经满足大部分需求。需要 Gemini 的话，建议开通后自己再测一遍。

## 便宜背后的限制，买之前得知道

**退款**：标准 VPS 首次注册 7 天内可申请退款，7 天后收 $1 手续费。ISP 系列在页面上明确标注 No refunds，买了就不退。

**流量**：所有套餐超出流量后端口限速到 1Mbps，不停机。1Mbps 大概就是发消息够用，看视频别想。

**港区住宅 IP 建站有坑**：HK-ISP 的 80、443、3389 端口可能被屏蔽，不适合直接建站，更适合解锁、代理、社媒运营。另外部分批次的 IP 段曾被标记过，买之前最好确认当前批次的情况。

**香港 Lite 的 IP 归属**：IPv4 显示为美国原生，IPv6 才是香港原生。想要“香港 IP”的效果，这一档给不了。

**库存**：热门低价款经常售罄，补货可能要等几周。CN2 GIA 入门款和 Elite 1GB 都出现过缺货。

**年龄**：2023 年成立，最老的用户也就用了两年多。这一点没法靠文章弥补，只能自己控制风险，核心业务别全押上去。

社区里被反复提到的是价格便宜、优化线路稳、工单几小时内回复中文、退款到账不拖；被吐槽的是低价 Lite 高峰时段速度波动、部分套餐存在超售、IP 段偶尔被标记需要联系客服更换。

👉 [看香港 Lite 系列现在的库存和价格](https://bytevirt.com/store/vps-hk-kvm?aff=2324)

## 按场景选，别按价格选

**只想练手学 Linux、跑脚本、做跳板**：香港 Lite 512MB，$12/年。亏了也就一顿饭钱，别指望速度。

**有个小站要给国内访客看**：CN2 GIA 512MB，$66/年。这是全系唯一有三网 CN2 实测的机型，163ms 的均值对轻量站点够用。

**要跑面板、数据库、几个容器**：CN2 GIA 1GB，$12/月，先月付跑一个月再说。

**人在北方、用联通**：日本 DC3，1GB $22/年。联通 9929 家宽到上海约 38ms，这个延迟比洛杉矶好一大截，价格还便宜。

**日本或东南亚方向的业务**：日本 Premium 1GB $15/季，或新加坡 Premium 2GB $15/月，IIJ / NTT 线路，移动用户体验更好。

**TikTok、跨境电商、流媒体解锁**：香港住宅 IP 512MB $5.50/月，或日本住宅 IP 1GB $10/月。记住这两档不退款。

👉 [查看日本 DC3 年付套餐](https://bytevirt.com/store/vps-jp-kvm?aff=2324)

## 和搬瓦工、DMIT 比，差在哪

|  | 成立时间 | 入门价 | CN2 GIA 起价 | 退款 | 住宅 IP |
| --- | --- | --- | --- | --- | --- |
| ByteVirt | 2023 年 | 年付十几美元起 | $66/年 | 7 天内，之后 $1 手续费 | 有 |
| 搬瓦工 | 2012 年 | $49.99/年起 | $299.99/年起 | 30 天 | 无 |
| DMIT | 2018 年 | $39.9/年起 | $139.9/年起 | 按条款 | 无 |

搬瓦工的优势是运营年限和 30 天退款，代价是 CN2 GIA-E 起价 $299.99/年，是 ByteVirt 的 4 倍多。DMIT 的洛杉矶 LAX.Pro.TINY 是 1 核 2GB、$9.99/月，支持支付宝，配置比 ByteVirt 的 512MB 宽裕，年化下来 $120 左右。

预算卡在每年一百美元以内、又要 CN2 回程的，ByteVirt 这个价位目前没有太多对手。要的是“出问题有人兜底、随时能退”，那就该多花钱买老牌。

## 常见问题

**支持支付宝吗？**
支持，另外还有信用卡、PayPal、USDT。付款后基本几分钟拿到 VPS，面板是中文的，开机、重启、重装、快照都能一键操作。

**能退款吗？**
标准 VPS 首次注册 7 天内可申请，7 天后收 $1 手续费。ISP 系列明确不退款。特价款和随机配置款也常被列为不退款，下单前看一眼产品页说明。

**512MB 够不够用？**
实测系统显示可用内存 454MB。跑单个代理、一个静态站、一个轻量脚本够；装宝塔面板加 MySQL 就不够了，直接上 1GB。

**能看 Netflix、用 ChatGPT 吗？**
洛杉矶 CN2 GIA 512MB 实测 Netflix、Disney+、Prime Video 都是美区解锁，ChatGPT 和 Claude 可用，Gemini 不可用。想要 Gemini 得另找机器，或者开通后自己再测。

**和搬瓦工的区别？**
价格差 4 倍多，年限差 9 年，退款期差 23 天。线路都是 CN2 GIA，ByteVirt 的实测数据来自第三方自费购买，搬瓦工的稳定性口碑积累更久。

**优惠码怎么用？**
结账页有输入框，填完点 Validate 看实际折扣。目前能查到的码有：9YNBMBB805（2 周年庆循环 9 折）、WELCOME25（首购 25%）、BV2026（年付 8 折）、4XCFWA2AC3（新购 20%）、KGEX7GEM3M（香港 Lite 首发 8 折）。这些码时效性强，多半限定产品或新用户，能不能用当场验证，别提前规划折扣。

## 最后：按这个顺序做决定

只要一台便宜机器练手，香港 Lite 512MB $12/年；要给国内访客用，CN2 GIA 512MB $66/年；要跑面板和多容器，CN2 GIA 1GB $12/月；人在北方用联通去日本，DC3 1GB $22/年；做 TikTok 或流媒体，香港住宅 IP 512MB $5.50/月。

下单前确认三件事：能月付的先月付，别一上来就年付，512MB 那档没有月付选项是唯一的例外；开通后立刻跑一遍回程路由，确认实际走的是不是你买的线路，Elite 尤其需要这一步；翻一遍产品页的退款说明，ISP 类不退款这条没有商量余地。

👉 [按系列查看 ByteVirt 全部套餐](https://bytevirt.com/aff.php?aff=2324)
