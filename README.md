# 外链建设说明（给 Muse）

> 2026-12-06 用户决定："外链用muse再做"，记录"要放账号密码"，选"明文放进 git"。
> 本仓库 `jzwgogogo-a11y/wildgeese-backlinks`（私有）是外链工作的唯一记录处：做了什么、在哪个平台、用什么账号，全部记在这里并提交到 git，方便 Muse、agy、claude 查重和对账。官网代码在另一个仓库 `new-wildgeese-website`，这里不放网站代码。

## 1. 四个文件

| 文件 | 记什么 |
|---|---|
| `README.md` | 本说明（怎么做、怎么记、怎么提交） |
| `backlinks.md` | 外链记录表：每条外链一行 |
| `accounts.md` | 平台账号表：登录网址、用户名/邮箱、密码（明文） |
| `LOG.md` | 工作日志：每次做完写一行 |

## 2. 每次开工前
1. `git pull --rebase origin main`
2. 打开 `backlinks.md` 和 `accounts.md`，确认这个平台**没做过、没被拒过**，有账号就直接用已有账号，不重复注册。

## 3. 做外链的原则（来自用户认可的 SEO 方法：相关性、质量、节奏，胜过数量）
- **只做相关的**：B2B 采购平台、劳保/安全/纺织服装行业目录、行业媒体投稿、供应商合作页、公司社交资料页（LinkedIn、YouTube 简介等）。不做与业务无关的站。
- **不买批量链接**：不用链接农场、PBN、群发评论/论坛签名、"100 条外链套餐"这类。
- **节奏**：第一批 10–20 条，分 2–4 周做完；之后每月 4–8 条持续补。不要一天做很多，也不要做完一批就停。
- **信息必须真实**，只用下面第 4 节的公司信息，不编造证书、客户、产能、价格、交期。
- **指向合适的页面**：公司资料类指向首页 `https://wildgeeseworkwear.com/`；产品类平台指向对应品类页（如 `/hi-vis-vests`、`/hi-vis-rainwear`）；投稿文章指向相关博客文章或品类页。网址一律不带 `.html`。
- **链接文字（锚文本）**：多数用品牌名 `WILD GEESE` 或网址本身；少数用自然的关键词（如 hi vis safety vests manufacturer），不要每条都用同一个关键词。

## 4. 填资料用的公司信息（与官网仓库 CLAUDE.md 一致）
- 品牌：WILD GEESE（中文 大雁 WILD GEESE）
- 公司：Suqian Saidebao Technology Co., Ltd.（宿迁赛得宝科技有限公司）
- 网站：https://wildgeeseworkwear.com/
- 2008 年起生产高可视服装；起订量每款 100 件
- 认证：EN ISO 20471、ANSI/ISEA 107、AS/NZS 1906.4、EN ISO 11612、EN 1149-5、OEKO-TEX Standard 100、BSCI
- 电话/WhatsApp/微信：+86 18552709488；邮箱：info@wildgeeseworkwear.com
- 地址：No. 2 Weiye Road, Sucheng District, Suqian, Jiangsu, China（中国江苏省宿迁市宿城区伟业路2号）
- 工作时间：每周 7 天 9:00–18:00
- Facebook：https://www.facebook.com/wildgeesewear
- 公司简介可参考网站 /About 页的文字，不要另编数字。

## 5. 怎么记

### backlinks.md（每条外链一行，新的加在表格最下面）
| 字段 | 填法 |
|---|---|
| 日期 | 提交日期，如 2026-12-10 |
| 平台/网站 | 平台名 + 主页网址 |
| 类型 | B2B 平台 / 行业目录 / 投稿文章 / 供应商合作页 / 社交资料 / 其他 |
| 链接所在页面 | 我们链接实际出现的那个网址（审核中可先空着） |
| 指向页面 | 链到我们网站的哪个网址 |
| 锚文本 | 链接上显示的文字 |
| 是否 nofollow | 是 / 否 / 未知（右键检查链接的 rel 属性） |
| 费用 | 免费 / 金额 |
| 状态 | 已提交 / 审核中 / 已上线 / 被拒 / 已失效 |
| 备注 | 被拒原因、审核要多久、负责人联系方式等 |

### accounts.md（每个平台一行）
平台、登录网址、用户名/登录邮箱、密码、注册日期、绑定的手机号/邮箱、备注（二次验证方式等）。**新注册或改了密码就马上更新这里。**

## 6. 每月复查（每月第一周做一次）
1. 打开所有"已上线"的链接页面，确认链接还在、还能点到我们网站；没了就把状态改成"已失效"。
2. "审核中"超过 30 天没结果的，去平台查一下，更新状态。
3. 在 `backlinks.md` 最下面写一行月度小结：本月新增几条、上线几条、失效几条。
4. Google Search Console →"链接"→"外部链接"里看到的新来源，如果表里没有，也补记一行（类型写"自然获得"）。

## 7. 提交到 git
```
git add -A
git commit -m "backlinks: <做了什么，如 add Europages listing>"
git pull --rebase origin main
git push origin main
```
- 每做完一批（或每天收工时）提交一次。
- 本仓库只放外链记录，不放网站代码。
- 在 `LOG.md` 追加一行：`- 日期 | muse | 本次做了哪些平台 | 状态`。
