---
name: qtcloud-infra-object-storage
description: "判断存储桶能否下线或站点白屏时用：CDN 回源、桶内对象、发布流水线三处对齐。"
version: 1.0.0
author: 量潮科技
license: Apache-2.0
platforms: [linux]
metadata:
  quanttide:
    layer: storage
    object: object-storage
---

# 对象存储与 CDN

站点桶的公网入口通常只有 CDN 私有回源一条。判断一个桶能不能动，靠**三处对齐**，不靠印象：CDN 里有没有域名回源它、桶里还有没有对象、仓库里还有没有流水线往它发布。

## When to Use

- 判断某个桶能不能删
- 站点白屏、403、404，怀疑桶与域名不对齐
- 域名要迁到新应用（切桶）

**Don't use for**：网关路由（`qtcloud-infra-api-gateway`）；函数与代码包（`qtcloud-infra-function-compute`）。

## Procedure

1. **查三处**：CDN 域名列表与各自的回源目标；桶内对象数与最后更新时间；全仓还有哪些流水线声明了这个桶。
2. **按组合定处置**：三处都不指向它 → 可删；没有域名但有对象 → 孤儿，确认无引用后删；域名已被新应用声明 → **先建新桶、切域名、验 200，再删旧桶**；三处都在用 → 不动。
3. **下线顺序固定**：域名在前、桶在后。先停域名再删域名，最后删桶；反了就是「域名还在、回源 404 NoSuchBucket」。
4. **每步复查**：域名状态从 online 转 offline 再消失、`dig +short` 不再返回 CNAME、桶查询返回不存在。
5. **同步删流水线声明**：桶删了但 `deploy-*.yml` 还指着它，下次发布就把桶建回来。

## Pitfalls

- **没有 CDN 域名 = 没有出口**：桶里就算有内容也只是占位，随时可删。
- **一个域名只回源一个桶**：切桶必须先发布新桶、验 200，再删旧桶。
- **私有桶靠自定义域名直连打不开**：DNS 建了 CNAME 但桶没登记该域名时返回 `403 AccessDenied: The bucket you access does not belong to you`。这类桶要么按规范补 CDN，要么连 DNS 一起清掉。
- **删顺序错**：桶先删，域名回源立刻 `404 NoSuchBucket`。
- **泛域名证书过期容易被当成桶的问题**：HTTPS 打不开先看证书有效期，再查桶。

## Verification

- 域名侧：`dig +short` 不再指向该桶的 CNAME，CDN 列表里查不到该域名
- 桶侧：桶查询返回不存在
- 站点侧：仍在服务的域名 200；被下线的域名解析失败
- 仓库侧：`grep` 全仓不再有流水线声明该桶
