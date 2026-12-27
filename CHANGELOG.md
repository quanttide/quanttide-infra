# Changelog

## [Unreleased]

- qtcloud-infra provider 与 cli `0.2.0-alpha.1` 上线：网关路由多 `parameters`（声明的查询/请求头参数）、CDN 域名多 `certificate_expires_at` 与 `cname`、观测快照多采集元数据（`collected_at`／`collected_by`／`source`）、新增探测快照 `GET/PUT /probes`、`GET /drift` 多 `warnings`（`certificate_expiring` 60 天窗口与 `probe_unhealthy`，不塞进四态漂移）
- 按 `scripts/bootstrap/seed_cloud_state.py` 登记 code／devops／infra 三个云的现网情况：82 条网关路由（code 24／devops 46／infra 12，带参数与发布状态）、6 条 CDN 域名（带证书到期与 CNAME）、9 条探测；`GET /drift` 归零、88 条变更回写 applied
- 网关侧修一处配置坑：`ServiceTimeout` 单位是毫秒，原写 60＝60ms，数据一多 `/drift` 与整份 `PUT /observed` 一秒内收 `D504TO`；改 60000 后全绿，并补 `/qtcloud-infra/probes` 两条路由
- qtcloud-infra 新增命令行端位 `src/cli`（`cli/v0.1.0-alpha.1`）：命令面只调 provider 现有接口——`whoami`／`routes [--service]`／`desired get|put`／`observed get|put`／`drift`／`changes list|report`；令牌沿用共享凭据文件，网关 504 自动重试，写侧是整份替换；配套 `release-cli.yml`（`cli/*` tag）。它是 `qtfounder infra` 下线后的宿位，但**不含本地订阅调度**
- 新增 data/profile/quanttide-tech/qtcloud-gitea.md、qtcloud-pi.md：记录预留实例默认值导致常驻成本、Agent Sandbox 服务沙箱按需化方案，并同步 infra-notes 与 app-deploy 的常驻/按需判据；qtcloud-pi 迁 FC 按量函数与旧资源清理已完成并回填验证。
- 新增 data/profile/quanttide-tech/nas.md（文件存储 NAS 引入规划）：沿用 quanttide-<env> 命名、一环境一个文件系统，首台 quanttide-prod——通用型-NFS、两可用区挂载点、FC 函数挂载；服务已开通，文件系统与两挂载点经 terraform 建成并回读验证，函数挂载待产品仓发布。
- 新增算家云一键 CLI：登录、区域/节点/镜像查询、创建实例、开关机、开端口，`up`/`down` 两命令打通容器中心流程；代码在实验室仓 `quanttide-infra-lab`（`examples/quanttide-infra-lab` 入口），接口逆向自容器中心前端并实证。
- 卡价同步为专业版节点实测价：4090 ¥1.98/卡时（西南A区）、5090 ¥2.92/卡时（西南E区），首页 1.24/2.68 标注为最低档起价；library 与档案四处成本账同步。
- data/profile 清空示例骨架（IaaS/PaaS/SaaS 占位、index、CHANGELOG、Jupyter Book 配置与发布流水线），配置改用 myst.yml，新增 quanttide-founder/suanjiayun.md（算家云基础设施配置方案）。
- 新增 data/library（quanttide-library-of-infrastructure），迁入自创始人素材库的阿里云与密钥管理参考。

- 注册六个子模块（早期仓库名 `*-of-cloud-computing`，随领域规范统一改为 `*-of-infrastructure` 后入库）：`data/profile`、`docs/tutorial`、`docs/handbook`、`docs/specification`、`docs/gallery`（原 usercase）、`docs/essay`（原 industry-report）；README 由「待补充」改为数据/文档两表
- 初始化领域仓库：注册语境（`data/context` → `quanttide-context-of-infrastructure`）；journal、archive、brochure 等其余数据资产暂未创建。
