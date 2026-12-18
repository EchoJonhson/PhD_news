# phd-assets-261218 — PhD 原件归档（截至 2026-12-18）

## 范围
- 来源：`tasks/r1-a`（条目 1–58, 174）、`tasks/r1-b`（59–116, 175–176）、`tasks/r1-c`（117–173）三份 `manifest.csv`。
- `master-manifest.csv`：三份任务 manifest 原样合并（510 行），首列 `task` 标明来源任务，其余列与原 manifest 相同。
- 分布：public 136 行 / local-only 363 行 / 未下载（blocked/gated）11 行。全部带路径的条目 sha256 与字节数已对本地文件复核一致。

## 公开发布（EchoJonhson/PhD_news）
- 仅发布 manifest 中 `path` 以 `assets/public/` 开头的 136 个文件（公开许可：CC BY / CC BY-SA / OGL v3.0 / 美国联邦政府公有领域 / Etalab / dl-de/by / Idescat 等）。
- 136 个公开文件全部上传（最大为 `r1-a/35_leo_2023-24_all_data.zip`，73,231,830 字节，OGL v3.0，低于 GitHub 普通 Git 单文件 100MB 限制，未使用 LFS）。
- 三份任务原 manifest 位于 `archive/manifests/phd-assets-261218/tasks/<task>/manifest.csv`；合并版 `master-manifest.csv` 与本 README 同目录。
- 仓库路径：`assets/public/phd-assets-261218/<task>/<原 assets/public/ 下相对路径>`；文件名保留原条目号前缀，可按任务与条目号区间追溯。
- 元信息：`archive/manifests/phd-assets-261218/`
  - `public-assets.csv`：136 个公开文件，含源 sha256、Git blob SHA-1、许可与来源 URL。
  - `source-download-index.csv`：全部 510 条来源下载索引，包括 local-only 与被阻断/门控（blocked_antibot、blocked、gated）条目；local-only 条目列出本地路径（local_path）、sha256、字节数与限制说明（restriction），但文件本身不上传。
  - `license-sha-metadata.json`：按许可分组及逐文件哈希。

## 本地私有保留（绝不上传公开仓库）
- 各任务 `assets/local/` 下所有文件（版权保留、许可不明、付费墙/部分付费墙及其派生图表）**只保存在本地**，**绝不**上传到 PhD_news 或任何公开仓库。
- 发布流程严格排除 `assets/local`；远端提交后已核对远端不存在任何 `assets/local` 路径。

## 敏感数据检查
- 扫描公开文件的 CSV/XLSX 列名、HTML/XML 文本及 ZIP 内 CSV 表头（含嵌套 ZIP），未发现个人标识列（姓名、邮箱、电话、出生日期、证件号、学号、地址等）。
- 未发现 token/签名/密钥类字符串或路径；文本中出现的邮箱仅为论文通讯作者、机构或出版方的公开联系方式。
- UK DfE LEO 数据 ZIP（条目 34、35）为官方聚合统计（OGL v3.0）；按发布说明，基于少于 13 人的数据点已被抑制。
