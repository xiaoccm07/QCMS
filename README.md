# QCMS 办公协同系统

QCMS 是一套面向企业日常办公的协同管理平台，覆盖组织架构、考勤、流程审批、任务与计划、邮件与消息、通讯录、文档库与系统权限等日常工作场景。

## 系统简介

平台以流程审批为主线，将用户与部门管理、考勤打卡、报销出差与请假审批、任务指派、工作计划、通知公告、站内邮件、文档归档汇总到同一套工作台中，减少在多个表格与聊天窗口之间反复确认的成本。系统前后端一体，页面由服务端直接渲染，部署时只需一套 JRE 与一个 MySQL 实例。

| 项目 | 说明 |
| --- | --- |
| 系统名称 | QCMS 办公协同系统 |
| 主站地址 | http://127.0.0.1:8088 |
| 上下文路径 | `/`（所有页面与接口均在根路径下） |
| 打包产物 | `target/qcms-1.0.0.war` |

## 技术栈

| 类别 | 说明 |
| --- | --- |
| 运行环境 | JDK 8，内嵌 Tomcat（Spring Boot 打包为 war） |
| 框架 | Spring Boot 1.5.6.RELEASE |
| 数据访问 | MyBatis 1.3.0（XML 映射）+ Spring Data JPA / Hibernate 混用，分页使用 PageHelper |
| 数据库 | MySQL 5.7，字符集 utf8mb4 |
| 视图 | FreeMarker 服务端模板（`.ftl`），模板目录 `src/main/resources/templates` |
| 前端 | Bootstrap 3 + jQuery，静态资源位于 `src/main/resources/static` |
| 文件上传 | commons-fileupload，单文件上限 500MB，单请求上限 200MB |
| 会话 | HttpSession 登录态，拦截器统一校验 |

## 功能模块

页面模板位于 `src/main/resources/templates/`，对应控制器位于 `src/main/java/com/qicms/core/controller/`。

| 模块 | 页面 | 说明 |
| --- | --- | --- |
| 登录与工作台 | `login/login.ftl`、`index/index.ftl` | 登录、首页面板、个人工作台 |
| 用户与组织 | `user/usermanage.ftl`、`user/deptmanage.ftl`、`user/positionmanage.ftl` | 用户、部门、岗位维护与组织架构 |
| 员工档案 | `dossier/stafflist.ftl` | 员工档案列表与详情查看 |
| 考勤 | `attendce/attendcelist.ftl`、`attendce/monthtable.ftl`、`attendce/weektable.ftl` | 上下班打卡、日/周/月考勤统计表 |
| 流程审批 | `process/procedure.ftl`、`process/bursement.ftl`、`process/evection.ftl`、`process/overtime.ftl`、`process/holiday.ftl`、`process/regular.ftl`、`process/resign.ftl`、`process/flowmanage.ftl` | 报销、出差与出差费用、加班、请假、转正、离职、调岗的提交与逐级审核 |
| 任务 | `task/taskmanage.ftl`、`task/mytask.ftl`、`task/addtask.ftl` | 任务创建、指派、我的任务与任务详情 |
| 工作计划 | `plan/plantable.ftl`、`plan/planedit.ftl` | 计划填报、查看与进度跟踪 |
| 日程 | `daymanage/daycalendar.ftl`、`daymanage/daymanage.ftl` | 日历式日程管理 |
| 通知公告 | `inform/informmanage.ftl`、`inform/informshow.ftl` | 公告发布、列表、详情与分页 |
| 邮件 | `mail/mailmanage.ftl`、`mail/wirtemail.ftl`、`mail/allmail.ftl` | 站内邮件收发、邮件账号配置、发件箱与收件箱 |
| 讨论与投票 | `chat/chatmanage.ftl`、`chat/writechat.ftl`、`chat/votetable.ftl` | 讨论区发帖、回复、点赞与投票统计 |
| 通讯录 | `address/addrmanage.ftl`、`address/inaddrss.ftl`、`address/sharemess.ftl` | 内部与外部联系人、联系人分组、共享联系人 |
| 便签 | `note/notewrite.ftl`、`note/noteview.ftl` | 便签撰写、共享与查看 |
| 文件管理 | `file/filemanage.ftl`、`file/filetypeload.ftl` | 文件目录树、文件类型维护、上传下载 |
| 文档库 | `vault/paperlib.ftl` | 资料归档与附件上传 |
| 数据立方 | `cube/flexquery.ftl` | 自定义多条件组合查询与统计 |
| 系统管理 | `systemcontrol/usermanage.ftl`、`systemcontrol/menumanage.ftl`、`systemcontrol/control.ftl` | 菜单管理、用户状态、基础数据类型与系统配置 |
| 角色权限 | `role/rolemanage.ftl`、`role/roleset.ftl` | 角色维护与按角色分配菜单权限 |
| 模板与规则 | `tpl/ruleengine.ftl` | 业务规则配置页面 |

所有业务页面均需登录后访问，未登录访问任意业务页会跳转到登录页。

## 启动方式

### Docker Compose 一键启动（推荐）

前置：安装 Docker 与 Docker Compose。

```bash
git clone https://github.com/xiaoccm07/QCMS.git
cd QCMS
docker compose up -d --build
```

脚本会同时拉起 MySQL 5.7 与应用服务：MySQL 首次启动自动执行 `qcms.sql` 建库建表并写入初始数据，健康检查通过后再启动应用，完成后访问 <http://localhost:8088>。

常用命令：

```bash
docker compose logs -f app     # 查看应用日志
docker compose down            # 停止服务，保留数据卷
docker compose down -v         # 停止并清空数据库与上传文件
```

上传目录挂载在 `qcms-file`、`qcms-attach` 两个数据卷上，重启服务不会丢失文件。

### 手动启动

前置：JDK 8、Maven 3.6+、MySQL 5.7。

```bash
# 1. 建库并导入初始数据
mysql -uroot -proot -e "CREATE DATABASE qcms DEFAULT CHARACTER SET utf8mb4;"
mysql -uroot -proot qcms < qcms.sql

# 2. 按需修改 src/main/resources/application.properties 中的数据库连接

# 3. 启动开发服务器
mvn spring-boot:run
```

打包部署：

```bash
mvn clean package -DskipTests
java -jar target/qcms-1.0.0.war
```

启动后浏览器访问 <http://127.0.0.1:8088>。

## 默认账号

`qcms.sql` 内置了一套基础数据，管理员账号：

| 登录账号 | 初始口令 | 角色 |
| --- | --- | --- |
| `admin` | `123456` | 超级管理员 |

首次登录后建议通过「系统设置」修改口令，并按内部账号管理制度定期轮换。

## 配置项

`src/main/resources/application.properties` 中的关键项均支持环境变量覆盖，便于容器化部署：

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

固定配置：

- 文件上传：单文件上限 500MB，单请求上限 200MB
- MyBatis：`mapper-locations=classpath*:/mappers/*.xml`，实体别名包 `com.qicms.core.model.entity`
- FreeMarker：模板后缀 `.ftl`，开发期关闭模板缓存

## 数据库重置

业务数据在首次启动时由 `qcms.sql` 写入。如需恢复初始数据：

1. 停止应用服务；
2. 删除数据库 `qcms`，或执行 `docker compose down -v` 清空数据卷；
3. 重新启动服务并访问任意页面，系统会重新建表并写入初始数据。

## 目录结构

```
QCMS/
├── pom.xml                    Maven 构建配置
├── Dockerfile                 构建镜像：Maven 编译 → OpenJDK 8 运行
├── docker-compose.yml         应用 + MySQL 5.7 编排
├── qcms.sql                   数据库结构与初始数据
├── static/
│   └── image/                 静态图片
└── src/main/
    ├── java/com/qicms/core/
    │   ├── QcmsApplication.java   启动类
    │   ├── common/                拦截器、工具类、邮件发送、表单校验
    │   ├── controller/            业务控制器，按模块分包
    │   ├── mappers/               MyBatis Mapper 接口
    │   └── model/                 实体与视图对象
    └── resources/
        ├── application.properties 主配置
        ├── hibernate.properties    JPA 配置
        ├── log4j.properties        日志配置
        ├── mappers/                MyBatis XML 映射
        ├── templates/              FreeMarker 页面模板
        ├── static/                 bootstrap / css / js / fonts
        └── deploy/                 Nginx 等部署参考文件
```

## 数据模型

数据库共 53 张表，统一使用 `aoa_` 前缀按业务域划分：

| 表 | 业务域 |
| --- | --- |
| `aoa_user`、`aoa_dept`、`aoa_position`、`aoa_role_`、`aoa_sys_menu` | 组织、用户、岗位、角色与菜单 |
| `aoa_attends_list`、`aoa_schedule_list` | 考勤记录与排班 |
| `aoa_process_list`、`aoa_bursement`、`aoa_evection`、`aoa_overtime`、`aoa_holiday`、`aoa_regular`、`aoa_resign` | 审批流程与各类单据 |
| `aoa_task_list`、`aoa_plan_list` | 任务与工作计划 |
| `aoa_notice_list`、`aoa_in_mail_list`、`aoa_mail_reciver` | 通知公告与邮件 |
| `aoa_discuss_list`、`aoa_reply_list`、`aoa_vote_list` | 讨论、回复与投票 |
| `aoa_file_list`、`aoa_file_path`、`aoa_attachment_list` | 文件与附件 |
| `aoa_user_log`、`aoa_user_login_record`、`aoa_traffic` | 登录记录与操作日志 |

完整表结构见 `qcms.sql`。
