---
name: qtcloud-infra-function-compute
description: "要更新线上函数或发布后线上没变时用：先判形态，代码包走 OSS 字段更新。"
version: 1.0.0
author: 量潮科技
license: Apache-2.0
platforms: [linux]
metadata:
  quanttide:
    layer: compute
    object: function-compute
---

# 函数计算发布

同一个函数名可能是「容器镜像」，也可能是「自定义运行时 + 代码包」，两者发布方式完全不同。**先判形态，再选路线**，否则整套流水线都会打在空处。

## When to Use

- 更新线上函数（新代码、新接口、修 bug）
- 流水线跑绿了但线上行为没变
- 线上查不到版本号，怀疑跑的是旧构建

**Don't use for**：网关路由（`qtcloud-infra-api-gateway`）；桶与 CDN（`qtcloud-infra-object-storage`）。

## 先判形态

看两个字段：`customContainerConfig` 是否为 `null`、`customRuntimeConfig.port` 是否有值。前者为空而后者有值，就是**代码包 + 自定义运行时**（如 `runtime: custom.debian12`）——此时「推镜像、函数拉镜像」那套不成立。

## Procedure（代码包路线）

1. **摸现状**：取运行形态、端口、健康检查路径、`codeSize`、`codeChecksum`、环境变量。
2. **备份并记数字**：把当前代码包备份出来，同时记下 `codeSize` 与 `codeChecksum`——回滚后按这两个值确认复原。「备份包在 `/tmp`」不算回滚手段，`/tmp` 会被清；要留就放桶里并写一条回滚命令。
3. **解包看结构**：确认目录层级、入口脚本、资源目录位置。新包照这个形状装。
4. **交叉编译**：静态编译目标平台二进制，文件名与旧包一致。
5. **上传并更新**：先把 zip 传到对象存储，再用 `update-function --code ossBucketName=<桶> ossObjectName=<键>`。函数会自己把包拷进它的代码桶，回读到的 host 变成函数自己的桶即说明不再依赖你传的对象，可删掉临时对象。
6. **回读验证**：`codeSize`/`lastModifiedTime` 变化 + 三条接口（健康检查、版本、主接口）。

## Pitfalls

- **`--code zipFile=<本地路径>` 走不通**：CLI 原样透传，服务端要 base64，报 `400 InvalidArgument: zipFile is invalid`；`@path`、`file://` 同样失败，塞 base64 进命令行又会撞参数长度上限。走 OSS 字段。
- **传文件类参数绝不能用空值试探**：`--code zipFile=`（空值）会被接受并**把函数代码清空**（`codeSize=0`、`codeChecksum=0`，线上立刻报错）。摸 CLI 语义用只读接口或副本函数。
- **环境变量名以服务代码为准**：文档或任务书里写的名字可能已经过时，按代码里的真名传，别反过来改代码迁就文档。
- **环境变量、内存、超时、健康检查、端口一律不动**：换代码不需要碰配置。
- **函数常在 terraform 之外**：`terraform apply` 不更新它；要么手工更新，要么先 import 资源。
- **镜像路线的两个坑**：构建默认带的 provenance/sbom attestation 会让平台拒收（`platform of image is unknown/unknown`）；同一镜像 tag 复用时平台不重拉，要用不可变 tag。

## Verification

- 回读 `codeSize` 与 `lastModifiedTime` 已变
- 健康检查 200，版本接口返回代码里写的版本号
- 主接口回归通过；原本的鉴权行为未被绕过
- 如需回滚，备份包的 `codeChecksum` 与 `codeSize` 能复原到原值
