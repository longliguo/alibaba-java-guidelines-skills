---
name: alibaba-java-guidelines
description: 依据《阿里巴巴 Java 开发手册》黄山版 v1.7.1 编写、重构或审查 Java、MyBatis 和 MySQL 代码，核对规约条号与等级。适用于 Java 类与接口、集合与并发、异常与日志、单元测试、接口安全、SQL 与表索引设计、分层和依赖管理，以及手册条文咨询。
---

# 阿里巴巴 Java 开发规约 · 黄山版

## 执行流程

1. **选章。** 根据代码行为和调用方查场景表或章节索引，先在选定章节内查条文和说明。只有找不到对应章节、相关章节仍缺依据或条文冲突未解时，才用操作名和同义词检索整个 `references/`。
2. **判级。** 同一行为涉及多条规约时，分别核对适用条件。【推荐】【参考】不能抵消适用的【强制】。按条文标记引用文件号、原条号和等级，如 `07/10【强制】`。`01/17`、`04/13` 按子项定级，如 `04/13 第 3 项【推荐】`。
3. **执行。** 编写或重构时只改任务范围内的代码，交付前复核适用的强制条款，修正并复验。审查或咨询时只给结论、依据和必要建议，不改文件。条件不明就分情况说明，缺少依据不判违规。

区分手册条文、项目要求和工程建议。需要选型或兼容性建议时查[工程说明](engineering.md)。仅在查原文、附录或核实差异时打开本地 PDF，以原文为准。阅读器页码比正文页码大 3。

## 跨章节场景

| 任务 | 按涉及的行为选读下方文件 |
|---|---|
| 页面跳转 | 站内转发、重定向与外部地址生成查 13、26。外部目标地址校验另查 19 |
| 接口 | 契约和分页 13，入参校验 19，普通方法返回 null 16，错误响应 13、15 |
| 敏感数据 | 页面展示 19，日志 17 |
| 布尔字段 | POJO 命名 01，表字段 20，MyBatis 映射 23 |
| 数据访问 | 用户输入参与 SQL 查 19、23，聚合与查询列 22、23，事务异常 16、23 |
| 并发更新 | 防止更新丢失 09，资金选锁同时查 10，金额表示查 04 |

## 章节索引

| 文件 | 原条号 | 适用场景 |
|---|---|---|
| [01 命名](references/01-命名风格.md) | 1–19 | 命名、布尔属性、接口与实现、Service 和 DAO 方法名 |
| [02 常量](references/02-常量定义.md) | 1–6 | 魔法值、数值后缀、枚举 |
| [03 代码格式](references/03-代码格式.md) | 1–13 | 缩进、括号、空格、换行、行长、方法行数 |
| [04 对象](references/04-OOP规约-强制.md) | 1–18 | 接口签名、equals、包装类型、金额、BigDecimal、POJO、序列化 |
| [05 对象](references/05-OOP规约-推荐.md) | 19–26 | split、方法顺序、StringBuilder、final、clone、访问控制 |
| [06 日期时间](references/06-日期时间.md) | 1–7 | 格式、时间戳、SQL 日期、闰年、月份。线程安全见 09 |
| [07 集合](references/07-集合处理-强制.md) | 1–15 | hashCode、isEmpty、toArray、addAll、toMap、subList、Arrays.asList、泛型、遍历、Comparator |
| [08 集合](references/08-集合处理-推荐.md) | 16–21 | 初始容量、diamond、entrySet、Map 的 null 限制、去重 |
| [09 并发](references/09-并发处理-强制.md) | 1–12 | 线程池、命名、单例、SimpleDateFormat、ThreadLocal 清理、加锁顺序、阻塞锁、tryLock、乐观锁、定时任务 |
| [10 并发](references/10-并发处理-推荐.md) | 13–19 | 悲观锁、CountDownLatch、随机数、双重检查锁、volatile、ThreadLocal 声明 |
| [11 控制语句](references/11-控制语句.md) | 1–14 | switch、分支、三目运算、卫语句、循环、参数校验 |
| [12 注释](references/12-注释规约.md) | 1–12 | Javadoc、类与方法注释、TODO、FIXME |
| [13 前后端](references/13-前后端规约.md) | 1–14 | API 契约、空列表、错误响应、JSON、大整数、分页、重定向、时间格式 |
| [14 其他](references/14-其他.md) | 1–9 | 正则、属性复制、Velocity、Math.random、枚举属性 |
| [15 错误码](references/15-错误码.md) | 1–13 | 来源、分级、用户提示、第三方错误码。具体编码见 [PDF 附 3（第 45–51 页）](assets/阿里巴巴Java开发手册（黄山版）.pdf#page=48) |
| [16 异常](references/16-异常处理.md) | 1–13 | 事务回滚、资源关闭、finally、返回 null、NPE、RPC |
| [17 日志](references/17-日志规约.md) | 1–14 | 门面、占位符、级别、异常堆栈、脱敏 |
| [18 单元测试](references/18-单元测试.md) | 1–16 | AIR、BCDE、Mock、断言、覆盖率、数据库测试 |
| [19 安全](references/19-安全规约.md) | 1–11 | 权限、请求校验、SQL 注入、XSS、CSRF、外部重定向、防重放、上传、脱敏、配置密码 |
| [20 建表](references/20-建表规约.md) | 1–16 | 表和列、索引命名、主键、时间字段、逻辑删除、decimal、is_xxx。外键、字符集见 22 |
| [21 索引](references/21-索引规约.md) | 1–11 | 唯一索引、组合索引、区分度、join、深分页、explain |
| [22 SQL](references/22-SQL语句.md) | 1–13 | 聚合、`COUNT(*)`、NULL、分页计数、外键与级联、存储过程、数据订正、别名、IN、utf8mb4、TRUNCATE |
| [23 ORM](references/23-ORM映射.md) | 1–10 | MyBatis、`SELECT *`、resultMap、参数绑定、update_time、@Transactional |
| [24 应用分层](references/24-应用分层.md) | 1–3 | Controller、Service、Manager、DAO、异常出口、DO、DTO、BO、Query、VO |
| [25 二方库](references/25-二方库依赖.md) | 1–13 | GAV、版本仲裁、SNAPSHOT、依赖冲突、发布 |
| [26 服务器](references/26-服务器.md) | 1–8 | 远程超时、连接、文件句柄、JVM、线程池隔离、重定向 |
| [27 设计](references/27-设计规约.md) | 1–20 | 设计评审、UML、弱依赖与降级、复用、文档、无障碍 |

## 核对说明

本规约库依据《阿里巴巴 Java 开发手册（黄山版 v1.7.1）》2022-05-11 修订版整理，收录正文 321 条规约。

- 文件路径：[assets/阿里巴巴Java开发手册（黄山版）.pdf](assets/阿里巴巴Java开发手册（黄山版）.pdf)
- 官方地址：[阿里巴巴 p3c 仓库中的黄山版 PDF](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)
