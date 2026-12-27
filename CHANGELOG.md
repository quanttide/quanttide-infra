# Changelog

## [Unreleased]

- qtcloud-infra 新增命令行端位 `src/cli`（`cli/v0.1.0-alpha.1`）：命令面只调 provider 现有接口——`whoami`／`routes [--service]`／`desired get|put`／`observed get|put`／`drift`／`changes list|report`；令牌沿用共享凭据文件，网关 504 自动重试，写侧是整份替换；配套 `release-cli.yml`（`cli/*` tag）。它是 `qtfounder infra` 下线后的宿位，但**不含本地订阅调度**
- 新增 data/profile/quanttide-tech/qtcloud-gitea.md、qtcloud-pi.md：记录预留实例默认值导致常驻成本、Agent Sandbox 服务沙箱按需化方案，并同步 infra-notes 与 app-deploy 的常驻/按需判据；qtcloud-pi 迁 FC 按量函数与旧资源清理已完成并回填验证。
- 新增 data/profile/quanttide-tech/nas.md（文件存储 NAS 引入规划）：沿用 quanttide-<env> 命名、一环境一个文件系统，首台 quanttide-prod——通用型-NFS、两可用区挂载点、FC 函数挂载；服务已开通，文件系统与两挂载点经 terraform 建成并回读验证，函数挂载待产品仓发布。
- 新增算家云一键 CLI：登录、区域/节点/镜像查询、创建实例、开关机、开端口，`up`/`down` 两命令打通容器中心流程；代码在实验室仓 `quanttide-infra-lab`（`examples/quanttide-infra-lab` 入口），接口逆向自容器中心前端并实证。
- 卡价同步为专业版节点实测价：4090 ¥1.98/卡时（西南A区）、5090 ¥2.92/卡时（西南E区），首页 1.24/2.68 标注为最低档起价；library 与档案四处成本账同步。
- data/profile 清空示例骨架（IaaS/PaaS/SaaS 占位、index、CHANGELOG、Jupyter Book 配置与发布流水线），配置改用 myst.yml，新增 quanttide-founder/suanjiayun.md（算家云基础设施配置方案）。
- 新增 data/library（quanttide-library-of-infrastructure），迁入自创始人素材库的阿里云与密钥管理参考。

- 注册六个子模块（早期仓库名 `*-of-cloud-computing`，随领域规范统一改为 `*-of-infrastructure` 后入库）：`data/profile`、`docs/tutorial`、`docs/handbook`、`docs/specification`、`docs/gallery`（原 usercase）、`docs/essay`（原 industry-report）；README 由「待补充」改为数据/文档两表
- 初始化领域仓库：注册语境（`data/context` → `quanttide-context-of-infrastructure`）；journal、archive、brochure 等其余数据资产暂未创建。
