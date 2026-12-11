# qtcloud-infra 技能集

基础设施云应用侧的可复用技能。每个技能是一个独立目录，`SKILL.md` 为主体，命名固定为 **`qtcloud-infra-<基础设施类型>`**——前缀标明归属（本应用的技能），后缀写基础设施对象类型本身，不写动作。

## 命名规则

| 层 | 后缀取值 | 例子 |
|---|---|---|
| 网络 | `api-gateway` | `qtcloud-infra-api-gateway` |
| 计算 | `function-compute` | `qtcloud-infra-function-compute` |
| 存储 | `object-storage` | `qtcloud-infra-object-storage` |

- 后缀用对象全称，不用缩写（写 `function-compute`，不写 `fc`；写 `object-storage`，不写 `oss`）。
- 一个对象一个技能；动作写进技能正文的 `When to Use` 与 Procedure，不写进目录名。
- 新增层（如 `dns`、`tls-certificate`）先在 `metadata.quanttide.layer` 里登记，再按同一套命名。

## 技能目录结构

```
assets/skills/
└── qtcloud-infra-<对象>/
    ├── SKILL.md          # frontmatter（name / description / metadata）+ 判据、Procedure、坑、Verification
    └── references/       # 可选：长表格、真命令样本、事故复盘
```

`SKILL.md` 的固定结构：

- **一句话本质**：这个对象为什么容易出事
- **When to Use / Don't use for**：触发条件，以及与相邻技能的分工
- **判据**：看到什么现象指向什么问题（先分辨，再动手）
- **Procedure**：带占位符的步骤，可换人照做
- **Pitfalls**：踩过的坑，一条一句
- **Verification**：回读什么才算完

## 脱敏要求

技能要能公开：不写真实域名、账号 ID、资源 ID、桶名、函数名、网关分组与 API 标识，一律用 `<桶>`、`<函数>`、`<分组>`、`<域名>` 占位。事故经过可以写，但去掉能指认到具体账号的痕迹（AK、ApiId、request id）。

## 目录

### 网络

- [qtcloud-infra-api-gateway](qtcloud-infra-api-gateway/SKILL.md)：网关按方法建路由；`I404NF`、服务默认 404 与 401 三种响应怎么判；`create-api`/`deploy-api` 的参数坑。

### 计算

- [qtcloud-infra-function-compute](qtcloud-infra-function-compute/SKILL.md)：先判运行形态（代码包 + 自定义运行时 vs 容器镜像）；代码包走 OSS 字段更新；空值参数会清空代码这条红线。

### 存储

- [qtcloud-infra-object-storage](qtcloud-infra-object-storage/SKILL.md)：桶能否下线的三处对齐（CDN 回源、桶内对象、发布流水线）；域名在前桶在后的删除顺序。
