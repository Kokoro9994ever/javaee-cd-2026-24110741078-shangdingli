# 架构与数据库设计

## 1. 技术架构

应用采用传统 Java EE 8 Web 分层并部署为 Maven WAR：浏览器 → Tomcat 9 → Servlet 控制器 → 业务/DAO 辅助类 → JDBC → MySQL 8。页面由 JSP/JSTL/EL 渲染；没有 Spring、ORM 或 SPA 框架。

| 层 | 主要文件/职责 |
|---|---|
| Web 控制与路由 | AppServlet 处理登录、角色、属性、方案、规则与计算请求；HelloServlet、HealthServlet 分别演示 Servlet 和数据库健康检查。 |
| 访问控制 | SecurityFilter 处理 UTF-8、安全响应头、会话登录门禁及写请求 CSRF 校验。 |
| 角色业务 | RoleService 校验角色输入并委托 RoleDao 查询、保存；其他简单 CRUD 保留在 AppServlet 中。 |
| 数据访问 | Db 读取环境变量/本地配置，创建 JDBC 连接并使用 PreparedStatement；配置文件通过 try-with-resources 读取。 |
| 数值规则 | GrowthCalculator 使用 BigDecimal 实现线性成长和等级/非负约束。 |
| 表现层 | src/main/webapp/WEB-INF/views 的 JSP/JSTL 页面与 assets/app.css。 |

## 2. 实体关系

text
growth_template 1 ── 0..N game_role
growth_template 1 ── 0..N growth_rule N..1 attribute_definition
game_role       1 ── 0..N role_attribute N..1 attribute_definition
admin_user       独立认证表


## 3. 表结构与用途

| 表 | 主键/唯一约束 | 关键字段与关系 |
|---|---|---|
| admin_user | id；username 唯一 | salt、password_hash，保存演示管理员认证数据。 |
| growth_template | id；name 唯一 | 方案名称和说明。 |
| game_role | id；code 唯一 | 名称、职业、稀有度、说明；growth_template_id 外键指向方案，删除方案时置空。 |
| attribute_definition | id；code 唯一 | 属性名称、单位和显示排序。 |
| role_attribute | 复合主键 (role_id, attribute_id) | base_value DECIMAL(13,4) NOT NULL DEFAULT 0；两列分别外键指向角色与属性，删除父行时级联删除；约束基础值非负。 |
| growth_rule | 复合主键 (template_id, attribute_id) | per_level DECIMAL(13,4) NOT NULL DEFAULT 0；外键指向方案与属性并级联删除；约束成长值非负。 |

**核对结论：**当前 sql/init.sql 中 role_attribute 定义是完整语句，并非被截断；其字段和复合主键与 AppServlet 的 LEFT JOIN、UPSERT 保存语句及线性计算查询一致。表定义后还有完整的成长规则建表语句。该项评语在当前仓库版本中不成立，因此保留正确 SQL，避免无依据改动。

## 4. 配置、事务与安全边界

- SQL 类型统一使用 MySQL 8 / InnoDB / utf8mb4。
- 角色基础属性与成长规则分别以父对象 ID + 属性 ID 作为复合主键；配置 POST 在连接级事务中批量写入，失败时回滚。
- 连接优先读取 GAME_DB_URL、GAME_DB_USER、GAME_DB_PASSWORD；可通过 GAME_CONFIG 或 -Dgame.config 指定属性文件，默认本地文件 config/db.local.properties。仓库模板为 config/db.example.properties。
- role_attribute 删除角色/属性时级联；growth_rule 删除方案/属性时级联；删除成长方案时角色引用置空。
- sql/init.sql 是保留数据的初始化/演示脚本，不包含 DROP，也不迁移已存在表的列结构。

更多需求和验收点见 [需求规格说明](需求规格说明.md)；环境要求及部署步骤见 [DEPLOY.md](DEPLOY.md)。
