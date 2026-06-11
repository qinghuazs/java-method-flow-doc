# Java Method Flow Doc

> 一个 Claude Code Skill：为 Java 业务方法生成**面向架构师视角的结构化中文流程文档**。
>
> 原名 `mfd`（Mermaid Flow Docs），`mfd` 仍可作为等价简称使用。

## 简介

给定一个 Java 业务方法（Service / Rule / DAO / Operate / Controller），本 skill 会分析其代码与完整调用链，产出一份结构化中文流程文档，而不是"代码翻译稿"：

- **C4 多层视角**组织内容：先系统上下文、后业务流程、再实现细节
- **Cynefin 复杂度域**自动判定文档深度（simple / standard / full），避免对简单方法过度文档化、对复杂方法文档不足
- 强调架构层语义：**设计决策（ADR）、质量属性（NFR）、失败模式（FMEA）、影响半径（fan-in / fan-out）**
- 时序图 / 流程图 / 状态图均使用 **Mermaid**，可直接在支持 Mermaid 的 Markdown 渲染器中查看

## 适用场景

- 复杂业务方法的代码评审前预研
- 新人 onboarding 的业务知识沉淀
- 线上问题排查前的链路梳理
- 稳定性回顾 / 技术债盘点

## 安装

本仓库即 skill 本体（单文件 `SKILL.md`）。将仓库目录软链接到 Claude Code 的 skills 目录即可：

```bash
ln -s /path/to/java-method-flow-doc ~/.claude/skills/java-method-flow-doc
```

重启 Claude Code 会话后，skill 自动生效。

## 使用方法

在装有目标 Java 工程的 Claude Code 会话中：

```
java-method-flow-doc <方法定位> [输出位置] [--mode replace|append] [--depth simple|standard|full]
```

`mfd` 为等价简称，例如 `mfd saveBeforeRule`。

### 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| 方法定位 | 是 | 简单方法名 `saveBeforeRule` / 全限定 `com.x.Y#m` / 带签名 `com.x.Y#m(String,Long)` |
| 输出位置 | 否 | 目录或文件路径。未提供时放到 `docs/` 下最相关的子目录；若不在 git 仓库则放到当前目录 |
| `--mode` | 否 | `replace`（默认，覆盖）/ `append`（追加新版本，前置 `## 修订版本 vN`） |
| `--depth` | 否 | `simple` / `standard`（默认）/ `full`，强制指定模板深度，覆盖自动判定 |

### 示例

```
java-method-flow-doc saveBeforeRule
java-method-flow-doc com.example.service.OrderService#createOrder docs/flow/
mfd batchSendAgain "docs/资金调度/下拨业务/06 下拨收款/" --mode append
mfd transferBetweenAccounts docs/资金调度/ --depth full
mfd queryById --depth simple
```

## 深度模式

| 深度 | 适用方法 | 典型信号 |
|------|----------|----------|
| `simple` | 单表 CRUD、无状态变更、无外部调用 | ≤30 行、无事务/锁 |
| `standard` | 一般业务方法（默认） | 有校验、分支、依赖服务 |
| `full` | Complex 域复杂方法 | 状态机、异步链路、跨系统交互、批量处理 |

## 产出文档结构

生成的文档最多包含 15 个章节（按 depth 自动裁剪）：

| 章节 | 内容 |
|------|------|
| 零 | TL;DR |
| 一 | 业务上下文（业务定义、术语表、DDD 领域定位、触发方式） |
| 二 | 系统协作（C4 上下文图、关键参与方） |
| 三 | 关键设计决策（ADR） |
| 四 | 核心流程（时序图、流程图、状态图、关键步骤解析） |
| 五 | 前置校验（规则明细 + 汇总表） |
| 六 | 外部系统交互 |
| 七 | 质量属性（NFR） |
| 八 | 异常与失败模式（错误码对照表、FMEA） |
| 九 | 影响半径与依赖矩阵（fan-in / fan-out、契约兼容性） |
| 十 | 测试与可观测性 |
| 十一 | 代码位置索引（方法行号、依赖服务、枚举常量、容量阈值） |
| 十二 | 技术债与演化 |
| 十三 | 常见问题与排查（典型失败场景、排查决策图、日志关键字） |
| 十四 | 文档元信息 |

## 与 method-api-doc 的区别

本 skill 产出**架构师视角的重型流程文档**（时序图 / ADR / NFR / 失败模式）；如果只需要给调用方的轻量接口契约（入参表 / 返回值 / 调用示例），请使用 `method-api-doc` skill。

## 仓库结构

```
java-method-flow-doc/
├── SKILL.md     # skill 本体（含完整执行步骤与文档模板）
├── README.md    # 本文件
└── LICENSE      # MIT
```

## License

[MIT](LICENSE)
