---
name: qtcloud-infra-api-gateway
description: "线上接口 404/401 判方向或要加网关路由时用：三种响应分辨、按方法建路由。"
version: 1.0.0
author: 量潮科技
license: Apache-2.0
platforms: [linux]
metadata:
  quanttide:
    layer: network
    object: api-gateway
---

# API 网关路由

网关只认**已声明的「方法 + 路径」**。服务里多出一个方法，网关上不会自动出现，请求根本到不了服务。

## When to Use

- 线上某个方法返回 `x-ca-error-code: I404NF`，或新加的接口调不通
- 要给服务端新方法补网关映射
- 判断一个 4xx/401 该改网关、改服务还是改鉴权

**Don't use for**：函数本身的部署（`qtcloud-infra-function-compute`）；静态站与桶（`qtcloud-infra-object-storage`）。

## 先分辨响应，别急着改

| 响应形态 | 含义 | 该改哪里 |
|---|---|---|
| 网关头带 `I404NF`、body 为空 | 网关没有这条方法映射 | 网关上建 API 并发布 |
| `404 page not found`（Go 默认体） | 请求已到服务，服务路由表里没有 | 改服务代码或重新部署 |
| `401` 且 body 是业务 JSON | 网关已放行，卡在鉴权 | 查身份校验 |
| `404` 且 body 是网关的 `API not found with <METHOD> <PATH>` | 同上第一种 | 同第一行 |

判错方向就会去改错地方：把服务当故障查一圈，问题其实在网关少一条映射。

## Procedure

1. **定位分组与域名**：列出分组，记下 `GroupId`、`GroupName`、自定义域名。分组可能在 terraform 之外，`terraform apply` 不会带它。
2. **列该分组的 API**：拿到现有方法的 `ApiId`、方法、路径、`DeployedStatus`。字段名以 `describe-apis` 的返回为准（`ApiSummarys.ApiSummary`），只看目标应用就按路径前缀过滤。
3. **取模板**：以**同路径已有的那条**为模板取完整定义并存一份备份，作为回滚与比对依据。
4. **建新方法**：`create-api`，只改名称、方法与路径参数，后端服务、VPC 绑定、超时、结果类型、可见性照抄模板。路径参数名沿用现网写法，不要为了贴代码改参数名。
5. **发布**：`deploy-api` 到 `RELEASE`，再 `describe-api` 回读 `DeployedStatus: DEPLOYED` 才算完。
6. **三层回读**：健康检查、版本或主接口、新方法本身（期望 401 而不是 `I404NF`）。
7. **清理**：临时文件与备份留在 `/tmp`，并在结论里报出备份路径。

## Pitfalls

- **`--app-code-auth-type DEFAULT` 会被拒**（`InvalidappCodeAuthType`）：去掉该参数与 `--allow-signature-method` 才通过。
- **环境参数是 `--stage-name` 不是 `--stage`**。
- **只建定义不发布**：`create-api` 成功但线上仍 404，必须 `deploy-api` 并回读状态。
- **CLI 参数统一 kebab-case**（`--group-id`、`--page-size`），驼峰会报 unknown flag。
- **网关资源常在 terraform 之外**：想靠 `terraform apply` 改路由行不通，先确认它是否在 state 里。

## Verification

- 新方法回读到 `DeployedStatus: DEPLOYED`
- 新方法返回 401（或业务错误），不再返回 `I404NF`
- 原有方法仍 200，未被破坏
