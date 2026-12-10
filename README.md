# QCMS 办公协同系统

QCMS（Office Collaboration Management System）是一套基于 Spring Boot 的企业内网办公协同平台，覆盖组织架构、考勤、流程审批、任务与计划、邮件与消息、通讯录、文档库、系统权限等模块。前后端一体：后端 Spring Boot + MyBatis/JPA，页面使用 FreeMarker 服务端渲染，前端基于 Bootstrap 3。

> ⚠️ **仅供内网 / 学习与研究环境使用。** 仓库中包含演示性质的不安全接口与明文凭据文件，请勿直接部署到公网，详见 [安全须知](#安全须知)。

---

## 目录

- [功能模块](#功能模块)
- [技术栈](#技术栈)
- [目录结构](#目录结构)
- [快速开始（Docker Compose）](#快速开始docker-compose)
- [本地开发](#本地开发)
- [配置项](#配置项)
- [默认账号](#默认账号)
- [数据模型](#数据模型)
- [安全须知](#安全须知)
- [许可与致谢](#许可与致谢)

---

## 功能模块

页面模板位于 `src/main/resources/templates/`，接口位于 `src/main/java/com/qicms/core/controller/`。

| 模块 | 模板目录 | 说明 |
| --- | --- | --- |
| 登录与工作台 | `login/`、`index/` | 登录、首页面板、个人工作台 |
| 用户与组织 | `user/` | 用户管理、部门、岗位、登录日志、个人资料；组织架构树 |
| 员工档案 | `dossier/` | 员工档案列表与详情 |
| 考勤 | `attendce/` | 上下班打卡、日/周/月统计表、补签与查看 |
| 流程审批 | `process/` | 审批流引擎：报销、出差及出差费用、加班、请假、转正、离职、调岗、流程配置与审核 |
| 任务 | `task/` | 任务创建、指派、我的任务、任务详情 |
| 工作计划 | `plan/` | 周/月计划填报与查看 |
| 日程 | `daymanage/` | 日历式日程管理 |
| 通知公告 | `inform/` | 公告发布、列表、详情、分页 |
| 邮件 | `mail/` | 站内信收发、邮件账号配置、邮件管理 |
| 讨论与投票 | `chat/` | 讨论区、回复、点赞、投票统计 |
| 通讯录 | `address/` | 内外联系人、联系人分组、共享联系人 |
| 便签 | `note/` | 便签撰写、共享给他人 |
| 文件管理 | `file/` | 文件目录树、文件类型、上传下载 |
| 文档库 | `vault/` | 文档资料库与附件上传 |
| 数据立方 | `cube/` | 自定义多条件灵活查询与统计 |
| 系统管理 | `systemcontrol/` | 菜单管理、角色权限、用户状态、基础数据类型、系统基础配置 |
| 角色权限 | `role/` | 角色增删改、按角色分配菜单权限 |
| 模板与规则 | `tpl/` | 规则引擎页面，用于业务规则配置 |
| 运维工具箱 | `ops/` | 内网连通性检测等运维小工具 |
| 注入实验 | `sqli/` | **故意保留的不安全演示接口**，用于安全教学，禁止在生产环境启用 |

---

## 技术栈

| 类别 | 选型 |
| --- | --- |
| 语言 / JDK | Java 8 |
| 框架 | Spring Boot 1.5.6.RELEASE（打包方式 `war`） |
| 持久层 | MyBatis 1.3.0（`src/main/resources/mappers/*.xml`）+ Spring Data JPA / Hibernate 混用 |
| 分页 | PageHelper 1.0.0 |
| 视图 | FreeMarker（`.ftl`，模板后缀、UTF-8） |
| 数据库 | MySQL 5.7，`utf8mb4` |
| 前端 | Bootstrap 3、jQuery、自定义 CSS/JS（`static/`） |
| 工具库 | fastjson 1.2.36、commons-fileupload、commons-io、jpinyin（汉字转拼音）、UserAgentUtils |
| 构建 | Maven，产物 `target/qcms-1.0.0.war` |

---

## 目录结构

```
QCMS/
├── pom.xml                     # Maven 构建配置
├── Dockerfile                  # 两阶段构建：maven 编译 → openjdk:8-jre-slim 运行
├── docker-compose.yml           # app + mysql 5.7 一键启动
├── qcms.sql                    # 数据库结构与初始数据（含演示数据）
├── static/
│   └── image/                  # 静态图片
└── src/main/
    ├── java/com/qicms/core/
    │   ├── QcmsApplication.java    # 启动类
    │   ├── common/                 # 拦截器、工具类、邮件、表单校验、网络探测
    │   ├── controller/             # 按业务模块分包（见功能模块表）
    │   ├── mappers/                # MyBatis Mapper 接口
    │   ├── model/                  # 实体与 VO（63 个实体）
    │   └── ...
    └── resources/
        ├── application.properties  # 主配置（支持环境变量覆盖）
        ├── hibernate.properties
        ├── log4j.properties
        ├── mappers/                # MyBatis XML
        ├── templates/              # FreeMarker 页面（约 150 个）
        ├── static/                 # bootstrap / css / js / fonts
        └── deploy/                 # Nginx、SSH 等部署参考文件
```

---

## 快速开始（Docker Compose）

前置：Docker 与 Docker Compose。

```bash
git clone https://github.com/xiaoccm07/QCMS.git
cd QCMS
docker compose up -d --build
```

启动后访问 <http://localhost:8088>。

Compose 会做三件事：

1. 拉起 `mysql:5.7`，首次启动自动执行 `qcms.sql` 建库建表并写入初始数据；
2. 等待 MySQL 健康检查通过后构建并启动应用；
3. 把上传目录挂载到 `qcms-file` / `qcms-attach` 两个数据卷，重启不丢文件。

常用命令：

```bash
docker compose logs -f app     # 查看应用日志
docker compose down            # 停止（保留数据卷）
docker compose down -v         # 停止并清空数据库与上传文件
```

> 首次执行若 MySQL 初始化较慢，应用可能先启动失败一次，`docker compose restart app` 即可。

---

## 本地开发

前置：JDK 8、Maven 3.6+、MySQL 5.7。

```bash
# 1. 建库并导入初始数据
mysql -uroot -proot -e "CREATE DATABASE qcms DEFAULT CHARACTER SET utf8mb4;"
mysql -uroot -proot qcms < qcms.sql

# 2. 按需修改 src/main/resources/application.properties 中的数据库连接

# 3. 运行
mvn spring-boot:run
```

打包部署：

```bash
mvn clean package -DskipTests
java -jar target/qcms-1.0.0.war
```

默认监听 `8088` 端口，`server.context-path=/`，因此所有页面与接口都在根路径下。

---

## 配置项

`src/main/resources/application.properties` 全部关键项均支持环境变量覆盖，便于容器化部署：

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SERVER_PORT` | `8088` | HTTP 端口 |
| `DB_HOST` | `localhost` | MySQL 主机 |
| `DB_PORT` | `3306` | MySQL 端口 |
| `DB_NAME` | `qcms` | 数据库名 |
| `DB_USER` | `root` | 数据库用户 |
| `DB_PASS` | `root` | 数据库密码 |
| `FILE_ROOT` | `./static/file` | 文件存储根目录 |
| `IMG_ROOT` | `./static/images` | 图片存储目录 |
| `ATTACH_ROOT` | `./static/attachment` | 附件存储目录 |

其他固定配置：

- 文件上传：单文件上限 500MB，单请求上限 200MB（`spring.http.multipart.*`）
- MyBatis：`mapper-locations=classpath*:/mappers/*.xml`，实体别名包 `com.qicms.core.model.entity`
- FreeMarker：模板后缀 `.ftl`，关闭缓存（开发期热更新）

---

## 默认账号

`qcms.sql` 内置了一套演示数据，管理员账号：

| 用户名 | 密码 |
| --- | --- |
| `admin` | `123456` |

**上线前务必修改**：清理演示数据、修改管理员密码，并为数据库设置强密码。

---

## 数据模型

数据库共 50+ 张表，统一使用 `aoa_` 前缀按业务域划分：

| 前缀 / 表 | 业务域 |
| --- | --- |
| `aoa_user`、`aoa_dept`、`aoa_position`、`aoa_role_`、`aoa_role_power_list`、`aoa_sys_menu` | 组织、用户、角色权限、菜单 |
| `aoa_attends_list`、`aoa_schedule_list` | 考勤与排班 |
| `aoa_process_list`、`aoa_bursement`、`aoa_evection`、`aoa_overtime`、`aoa_holiday`、`aoa_regular`、`aoa_resign` | 流程审批与单据 |
| `aoa_task_list`、`aoa_plan_list` | 任务与计划 |
| `aoa_notice_list`、`aoa_in_mail_list`、`aoa_mail_reciver` | 公告与邮件 |
| `aoa_discuss_list`、`aoa_reply_list`、`aoa_vote_list` | 讨论、回复、投票 |
| `aoa_file_list`、`aoa_file_path`、`aoa_attachment_list` | 文件与附件 |
| `aoa_user_log`、`aoa_user_login_record`、`aoa_traffic` | 登录与操作日志、流量统计 |

其余表可在 `qcms.sql` 中按 `CREATE TABLE` 检索。

---

## 安全须知

本项目定位为**内网学习与演示系统**，请在使用前阅读：

1. **明文敏感文件**：仓库中提交了 `src/main/resources/deploy/ssh/id_rsa`（SSH 私钥）、`static/.certs/server.key`、`keystore-pass.txt`、`.git-credentials.bak`、`application-prod.properties.bak` 等文件。**请立即作废并轮换这些凭据**，同时从版本库中移除。历史提交中的内容即使删除文件仍然存在，需要改写历史或视为已泄露处理。
2. **故意不安全的接口**：`sqli/`（注入实验）与 `ops/`（网络探测）模块保留了未经校验的拼接查询与命令调用，属于教学演示代码，**不要在生产环境启用**。
3. **默认凭据**：`admin/123456` 与数据库 `root/root` 仅用于本地体验。
4. **依赖版本较旧**：Spring Boot 1.5.6、fastjson 1.2.36、commons-collections 3.1、commons-fileupload 1.3.2 等版本存在已公开漏洞，生产使用前应整体升级。
5. **加固建议**：关闭 FreeMarker 模板缓存之外的调试端点，为上传目录配置白名单校验，数据库账号降权为最小权限，前置 Nginx 做限流与访问控制。

---

## 许可与致谢

表名前缀 `aoa_` 沿用了早期开源 OA 系统的数据模型设计，本项目在其基础上重构为 Spring Boot 架构并扩展了任务、计划、文档库、数据立方等模块。

未附带明确的开源许可证文件；如计划对外发布或商用，请先补充 `LICENSE`。
