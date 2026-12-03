# TIC 信息源分级与配置（v2 · 2026-11-23 整改 + 当日增量实测）

## 分级
- **S 一手**：官方文档/博客、GitHub Releases（官方 API 取 release notes）、官方路线图、论文原文、监管/交易所/央行公告。
- **A 专业**：权威媒体、研究机构、可引用的行业报告（InfoQ、CNCF、Payments Dive、Banking Dive 等）。
- **B 社区**：Hacker News、Reddit、技术博客/开发者社区。
- **C 线索**：社交媒体、自媒体、未验证转载。

## 原则
1. **正式日报只用原始来源链接**。Google News 等聚合链接只能用于发现线索。
2. **每个源都实测过**：HTTP 200 + 能解析出条目 + 条目带发布日期 + 条目链接指向原始发布方（实测条目中 `news.google.com` 包装页数量 = 0）。
3. 抓取必须带浏览器 UA——实测 `infoq.cn` / `baeldung` / `qbitai` 对无 UA 的 python-requests 直接返回 403/451，表现为「源不可用」，实际是 UA 被拦。
4. **UA 要会切换**：`paymentsdive` / `bankingdive` 反过来——Chrome UA 返回 403，`curl/8.5.0` UA 返回 200。代码里已实现 UA 回退链（Chrome → curl）。
5. **arXiv 用 API 不用 RSS**：`rss.arxiv.org` 与 `export.arxiv.org/rss/*` 只在 arXiv 公布时段更新，周末稳定返回 892 字节空 channel（实测连续 3 次重试均 0 条）；API 按 `submittedDate` 排序稳定返回。
6. **GitHub Release 用官方 API**：`api.github.com/repos/<o>/<r>/releases/tags/<tag>` 取 body 与 `published_at`；HTML 页面只有 JS 渲染 + 登录提示，抓下来是导航噪音。
   - **匿名 API 限额 60 次/小时/IP**：日报一次要抓十几个 release，很容易把额度用完 → API 403 → 发布时间丢失。
     已加兜底：API 失败时走 HTML 的 `.markdown-body`，并从 `<relative-time datetime="...">` 反解官方发布时间、从 URL 反解仓库名。
7. **非标准日期格式要单独处理**：FCA 的 `pubDate` 是 `Thursday, November 19, 2026 - 17:19`，标准 RFC822 解析器会静默返回 `None` → 整源被当成「无日期」丢弃。已加自定义 `strptime` 分支。
8. **中文源**：`oschina` / `solidot` / `qbitai` / `ithome` / `juejin` / `cnbeta` 均实测可用（带 UA）。

## 当前生效配置（`tic_utils.DOMAIN_RSS`，共 70 个源）

### AI 技术（19）
| 源 | URL | 类型 |
|---|---|---|
| OpenAI News | https://openai.com/news/rss.xml | S |
| Google DeepMind Blog | https://deepmind.google/blog/rss.xml | S |
| Google Research Blog | https://research.google/blog/rss/ | S |
| Hugging Face Blog | https://huggingface.co/blog/feed.xml | S/A |
| AWS ML Blog | https://aws.amazon.com/blogs/machine-learning/feed/ | S |
| NVIDIA Blog | https://blogs.nvidia.com/feed/ | S |
| Pinecone Blog（RAG/向量检索） | https://www.pinecone.io/blog/feed.xml | A |
| Spring AI Releases | https://github.com/spring-projects/spring-ai/releases.atom | S |
| MCP Servers / Python SDK Releases | github.com/modelcontextprotocol/*/releases.atom | S |
| A2A Protocol Releases | https://github.com/a2aproject/A2A/releases.atom | S |
| LangChain4j Releases | https://github.com/langchain4j/langchain4j/releases.atom | S |
| LangGraph / AutoGen / OpenAI Agents SDK / Google ADK Releases | github.com/*/releases.atom | S |
| InfoQ 中文 | https://www.infoq.cn/feed | A |
| arXiv cs.AI / cs.LG | export.arxiv.org/api/query | S |

### 金融科技（14，旧版此域为空，是「金融科技：0」的直接原因）
| 源 | URL | 类型 |
|---|---|---|
| SEC 新闻稿 | https://www.sec.gov/news/pressreleases.rss | S |
| FCA 新闻 | https://www.fca.org.uk/news/rss.xml | S |
| 欧洲央行新闻 | https://www.ecb.europa.eu/rss/press.xml | S |
| FSB 金融稳定理事会 | https://www.fsb.org/feed/ | S |
| Bank of England News | https://www.bankofengland.co.uk/rss/news | S |
| Finastra（金融核心系统厂商） | https://www.finastra.com/rss.xml | S |
| Open Banking UK | https://www.openbanking.org.uk/feed/ | S |
| Stripe Engineering（支付工程） | https://stripe.com/blog/feed.rss | S |
| Payments Dive | https://www.paymentsdive.com/feeds/news/ | A |
| Banking Dive | https://www.bankingdive.com/feeds/news/ | A |
| PYMNTS AI（金融 AI 应用） | https://www.pymnts.com/artificial-intelligence-2/feed/ | A |
| TechCrunch Fintech | https://techcrunch.com/category/fintech/feed/ | A |
| arXiv q-fin.CP / q-fin.ST | export.arxiv.org/api/query | S |

### Java 技术栈（22）
| 源 | URL | 类型 |
|---|---|---|
| Spring 官方博客 | https://spring.io/blog.atom | S |
| Spring Boot / Framework / Security / Cloud Releases | github.com/spring-projects/*/releases.atom | S |
| Spring Authorization Server Releases | github.com/spring-attic/spring-authorization-server/releases.atom | S |
| Nacos / Seata / XXL-JOB / Flowable / Quarkus / OpenJDK / Debezium / Dubbo / RocketMQ Releases | github.com/*/releases.atom | S |
| Elastic Security Labs（Java/JVM 漏洞分析） | https://www.elastic.co/security-labs/rss/feed.xml | S/A |
| Datadog Security Labs（CVE 一手分析） | https://securitylabs.datadoghq.com/rss/feed.xml | A |
| Snyk Blog（依赖安全） | https://snyk.io/blog/feed/ | A |
| GitHub Advisory Database（GHSA 发布流） | github.com/github/advisory-database/commits/main.atom | S |
| Baeldung（Java/Spring AI） | https://www.baeldung.com/feed | A |
| Red Hat Blog | https://www.redhat.com/en/rss/blog | A |
| InfoQ Java | https://feed.infoq.com/java/ | A |

### 行业动态（15）
| 源 | URL | 类型 |
|---|---|---|
| CNCF Blog | https://www.cncf.io/feed/ | A |
| Kubernetes Blog | https://kubernetes.io/feed.xml | S |
| Flink / Iceberg / Paimon / Doris / OPA / Kafka Releases | github.com/*/releases.atom | S |
| GitHub Blog | https://github.blog/feed/ | S |
| Docker Blog | https://www.docker.com/blog/feed/ | A |
| OSChina 开源中国（信创/开源） | https://www.oschina.net/news/rss | A |
| Solidot | https://www.solidot.org/index.rss | A |
| 量子位 | https://www.qbitai.com/feed | A |
| InfoQ / InfoQ 中文 | https://feed.infoq.com/ , https://www.infoq.cn/feed | A |

> 湖仓/数据基础设施选 Iceberg、Paimon、Doris、Flink，是为了覆盖用户的「湖仓一体 + Flink CDC」方向。
> MCP Servers / A2A / LangChain4j / Spring Authorization Server 是为了直接覆盖用户技术体系里的 MCP Server、Agent 微服务、Java AI。

## 实测不可用（不要再挂）
| 源 | 原因 |
|---|---|
| `export.arxiv.org/rss/*`、`rss.arxiv.org/rss/*` | 周末/非公布时段返回 0 条空 channel |
| `www.anthropic.com/news/rss.xml` | 404（Anthropic 无官方 RSS） |
| `openai.com/index/rss.xml` | 404（正确路径是 `/news/rss.xml` 与 `/blog/rss.xml`） |
| `www.theregister.com/headlines.atom`（及全部变体） | 反爬 proof-of-work 挑战页，返回 HTML |
| `blogs.openjdk.org/feed.xml` | 站点 TLS/网关故障 |
| `huggingface.co/papers/feed.xml`、`/daily-papers/feed.xml` | 401（需鉴权；`/blog/feed.xml` 可用） |
| `kafka.apache.org/feed.xml`、`flink.apache.org/feed.xml`、`redis.io/blog/rss.xml`、`apache.org/blog/feed.xml` | 404 → 改用 GitHub `apache/flink`、`redis/redis` 的 releases.atom |
| `www.pymnts.com/feed/`（主 feed） | 源自身 XML 非法 → 改用分类 feed `/artificial-intelligence-2/feed/` |
| `www.fsb.org/rss.xml` | 404 → 正确路径是 `https://www.fsb.org/feed` |
| `www.fatf-gafi.org/en/rss.xml`、`www.iso.org/rss.xml`、`www.cisa.gov/cybersecurity-advisories/all.xml` | 403 反爬 |
| `nvd.nist.gov/feeds/xml/cve-misc/nvd-rss-analyzed.xml` | 404 路径失效 |
| `www.finextra.com/rss/headlines.aspx`、`www.coindesk.com/arc/outboundfeeds/rss/` | 403 反爬 |
| `thepaypers.com/rss.xml`、`www.americanbanker.com/feed`、`blog.langchain.dev/rss/`、`osv.dev/blog/rss.xml` | 200 但返回 HTML，非 feed |
| `www.thepaypers.com`、`rss.sina.com.cn/tech/rollnews.xml` | 源已废弃（日期停在 2018-09） |
| `www.jiqizhixin.com/rss` | 302 → 返回 HTML（机器之心已下线 RSS） |
| `rsshub.app/*` | 403 公共实例限流 |
| 境内监管/交易所官网（csrc / pbc / sse / szse / chinaclear / hkex / caict） | 404 / 返回首页 HTML / 412 —— **基本不提供 RSS**，该域靠英文监管源 + 商业媒体补足 |
| `developer.aliyun.com/rss.xml`、`gitee.com/blog`、`cloud.tencent.com/developer/feed`、`blog.csdn.net/rss/list`（521）、`51cto.com/rss.xml`、`segmentfault.com/feed` | 404 / HTML / JS 挑战页 |
| `www.sec.gov` 原文页 | 对本机出口 IP 持续 403「Request Rate Threshold Exceeded」（RSS 本身可用，官方页面不可抓） |

## 访问方式
- cron 环境必须走代理：http://127.0.0.1:10808
- 本项目抓取 RSS 以 requests + XML 解析为主，不依赖浏览器渲染
- 每源都有 `limit`（单源最多取几条），控制候选池规模；分析预算按领域轮转分配
