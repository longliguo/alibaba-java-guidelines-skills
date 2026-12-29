# 阿里巴巴 Java 开发规约 Skill

`alibaba-java-guidelines` 是面向 Java、MyBatis 和 MySQL 的编程助手技能，收录[《阿里巴巴 Java 开发手册（黄山版 v1.7.1）》](assets/阿里巴巴Java开发手册（黄山版）.pdf)正文的 **321 条规约**。

编写、重构或审查代码时，助手按需查阅相关章节。引用规约时标明原条号和等级（强制、推荐、参考），另行说明团队约定和工程建议。

## 安装

[Skills CLI](https://github.com/vercel-labs/skills) 需要 Node.js 22.20 或更高版本。在项目根目录运行以下命令，按提示选择 Codex、Claude Code、Cursor 等编程助手。

```bash
npx skills add longliguo/alibaba-java-guidelines-skills
```

默认安装到当前项目。在命令末尾加上 `-g` 可安装到当前用户的技能目录，供多个项目使用。

## 使用示例

可以直接描述任务，也可以在请求中指定 `alibaba-java-guidelines`。

**审查改动**

```text
prompt：用 alibaba-java-guidelines 审查当前 Git 改动，按文件和行号列出违反强制规约的地方。
推荐项单独列出，先不要修改代码。
```

**编写代码**

```text
prompt：参照现有订单模块，实现按创建时间分页查询订单的接口，补齐 MyBatis 映射和边界测试。
```

**核对规约**

```text
prompt：线程池必须显式传入七个参数吗？请给出手册依据，并区分团队约定和工程建议。
```

## 审查示例

核对订单实付金额时，`paidAmount` 和 `orderAmount` 都是非空的 `BigDecimal`，业务只关心金额是否相等。

> **[04/10【强制】](references/04-OOP规约-强制.md) · 金额比较**
>
> `equals()` 同时比较数值和标度（scale），会把 `19.9` 和 `19.90` 判为不相等。这里应使用 `compareTo()` 比较数值。

```diff
- return paidAmount.equals(orderAmount);
+ return paidAmount.compareTo(orderAmount) == 0;
```

## 规约覆盖范围

| 主题 | 条数 | 典型场景 |
| --- | ---: | --- |
| 编程规约 | 160 | 命名、集合、日期、并发、接口设计 |
| 异常日志 | 40 | 错误码、异常处理、日志输出 |
| 单元测试 | 16 | 测试隔离、边界条件、异常路径 |
| 安全规约 | 11 | 权限校验、敏感数据、SQL 注入防护 |
| MySQL 数据库 | 50 | 建表、索引、分页、MyBatis 映射 |
| 工程结构 | 24 | 应用分层、依赖管理、服务器配置 |
| 设计规约 | 20 | 设计评审、弱依赖、单一职责 |

[章节索引](SKILL.md#章节索引)列出了全部 27 份规约文件。例如，`04/10` 指第 04 份文件中的手册第 10 条。每份文件顶部都有对应的 PDF 页码链接。

[工程说明](engineering.md)列出了容易误判的场景和示例的 JDK 版本要求。手册原文可在 [阿里巴巴 p3c 仓库](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)查阅。
