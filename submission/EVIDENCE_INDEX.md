# 交付材料与证据索引

## 必备评审材料

- [README.md](../README.md)：项目概览、功能、运行入口。
- [需求规格说明](../需求规格说明.md)：系统功能、业务规则及验收标准。
- [课程设计方案原件](../需求文档-课程设计方案.docx)：课程题目与课程改造方案背景，不替代系统需求规格。
- [架构与数据库设计](../ARCHITECTURE_DATABASE.md) 与 [初始化 SQL](../sql/init.sql)。
- [AI_LOG.md](../AI_LOG.md)：本课程设计的 AI 工具使用与人工核对记录。
- [DEPLOY.md](../DEPLOY.md)：环境、数据库、构建和部署步骤。
- [pom.xml](../pom.xml) 与仓库根目录源码。

## 核心实测证据

- final-build.log：Maven 构建及单元测试记录。
- integration.txt：HTTP 集成检查汇总。
- health.txt：应用与数据库健康检查结果。
- login.png、dashboard.png、roles-added.png、calculate.png、rule-error.png：关键页面与计算/校验截图。

## 补充或排错材料

- bundle-reproduction-build.log：离线源码恢复构建记录。
- validation.txt、compatibility.txt、database-added.txt、jdbc-errors.txt：验证过程和诊断摘要。
- partner/：搭档项目部署的独立补充材料，与本系统自身功能验收分开阅读。
- github-repository.png：仓库状态截图；提交历史以 GitHub 当前记录为准。

日志只保留课程验证证据，不作为凭据存储；如果后续发现认证头、Cookie、会话标识或真实密码，应移除对应材料并检查历史版本。

证据文件完整路径见本目录实际文件名；分级目的是帮助评审定位，不代表可忽略必备材料。
