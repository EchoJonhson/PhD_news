# 全球博士证据审计（末轮）

截至 2026-12-18，运行 `phd-audit-261218`。本次仅采用三组冻结 tasks，旧运行 `phd-global-review-261217` 仅用于旧行号、旧ID与URL定位映射。

## 结果

三组共 **189 条来源定位、162 条论断**，规范化网址168个、group 118个。任务输入状态真实计数为 **verified 4、disputed 1、unverified 157**。`c136` 已为 unverified，属于报告整理方法，不计博士实证。A-c1001、A-c1002、A-c1006 当前输入均为 unverified。verified 项仅作输入状态记录，严格意见栏列建议不通过项。

执行 `node scripts/validate-evidence.mjs runs/phd-audit-261218`，退出码 0，merged 重新生成并与三组输入逐条对齐。sources.csv 189行，claims.csv 162行，relations.csv 235行旧关系。旧库 137论断、235关系已按旧库行号、短ID、网址和定位重映射。228条关系直接沿用，7条因论断拆分转移，全部在 relations.csv 逐条说明。没有把旧关系计入当前272条关系统计。

## 逐网址核查与限制

旧定位记录按任务回报核实为 **一致139、部分22、受限1**。这些是研究员的原件回查记录，不能替代 verifier 独立全量重开。内容审计因此**未通过**。受限项包括付费墙、403、TLS、超时或二手转引，定位、数据对照与缺口逐项列于 sources.csv。旧目录的141网址与本审计的168个规范化网址不可混淆，新增补证与旧定位分开标记。

## 关键纠错

NISTEP有效回答由3,769更正为3,790。Nature博士生原始数据N=3,785与二次分析N=3,258分别保留，后者工时为有序档位均值。中国导师指导满意率89.1%为博士单列。EUA经费挑战分母为183校。Open Doors新闻稿只直接支持博士总数增长约3%，精确人数不从PDF定位推导。德国工时记录72.3%由54.9%完全无记录加17.4%自行记录构成。其余分母、口径和同源纠错见CSV。

## 检索记录

三类检索记录已汇入任务回报并按任务保留。r1-a、r1-b、r1-c 分别包含官方统计/原件、专业企业研究、权威研究机构及反证/勘误检索。报告不把回报记录当作 verifier 复核。因未独立全量重开，不能宣称内容通过。

## 方法与状态

`claims.csv` 保留每条输入状态。verified 仅表示任务所有者提交的状态，严格意见栏按两个独立group、整句直接支持、可证伪性和反证缺口重判。c136 单列不计实证。三份CSV和report只写入本次output。

### 三类实际检索记录

- **r1-a（14cf6e1d-6bdd-439a-a903-98a55e8d9feb）官方**：NISTEP/NII、教育部、OECD/Eurostat、澳大利亚 QILT、南非 CREST、瑞典 UKÄ/SCB 等原件与勘误；**专业企业**：Figshare/Nature 与 Digital Science 数据入口；**权威研究机构及反证**：Nature/Elsevier、心理健康综述、OpenAlex 检索及瑞典抽样调查。检索日均为 2026-12-18，受限项按任务回报保留。
- **r1-b（d100899b-0f12-4be6-aad5-aaadcc5a1b64）官方**：NCSES/SED/SDR、LEO、UKÄ、AQU、CGEE/RAIS、Destatis、加拿大调查等；**专业企业**：Revelio Labs、Lightcast、LinkedIn 等招聘与薪酬研究；**权威研究机构及反证**：IZA、PNAS、Nacaps、医疗登记队列、CEDARS 及勘误检索。检索日均为 2026-12-18，403、付费墙和二手转引逐项披露。
- **r1-c（ff0c59ae-da84-4636-b182-a67f9b456308）官方**：移民规则、法院判决、NSF GSS、联邦预算与德国立法原件；**专业企业**：BioSpace、CBRE、QS、Adecco、Envoy；**权威研究机构及反证**：NIH 通知转引、Sainburg 生活成本研究、Wonkhe/HESA、PRISMA/Cochrane/OpenAlex 方法材料。检索日均为 2026-12-18，原站 403、超时、付费墙和格式限制未被当作直证。

研究员记录证明检索和部分逐项回查已执行。verifier 尚未独立全量重开 189 个定位，因此内容审计未通过。
