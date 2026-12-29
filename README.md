# user-lab 个人实验 1—5 项目

Spring Boot 3.5.0 + MyBatis + MySQL 后端，Vue 3 + Vite 6 前端，涵盖用户 CRUD、前后端分离与 RESTful API、Git/CI、JWT 登录与权限控制、本地课程资料的 RAG 问答。

## 目录

- `backend/`：Spring Boot 后端（`com.example.userlab`）
  - 用户接口：`GET/POST/PUT/DELETE /api/users`
  - 登录：`POST /api/auth/login`
  - 问答：`POST /api/ai/ask`（需要 `ai:ask` 权限）
  - 资料：`backend/knowledge/course.txt`
- `frontend/`：Vue 3 前端（`http://localhost:5173`）
- `.github/`：PR 模板与 GitHub Actions CI 配置

## 环境变量（后端进程）

在启动后端的终端中设置，不要把真实值写入源码或提交到 Git：

| 变量 | 说明 |
| --- | --- |
| `DB_USER` | MySQL 用户名（如 `labuser`） |
| `DB_PASSWORD` | MySQL 密码 |
| `JWT_SECRET_B64` | 32 字节随机数的 Base64，用于签发 JWT |
| `LLM_URL` | 兼容 OpenAI Chat Completions 的完整接口地址（`/v1/chat/completions`），远程必须 HTTPS，仅本机允许 HTTP |
| `LLM_MODEL` | 模型名 |
| `LLM_API_KEY` | 模型 API Key |

可选测试变量：`LAB_PASSWORD`（生成 BCrypt 摘要）、`RUN_LLM_TEST=1`、`OPENAI_API_KEY`、`OPENAI_BASE_URL`（Java SDK 提示练习，普通 `mvn test` 会跳过）。

## 数据库

建库 `user_lab` 并执行以下表结构（首次初始化；实验四脚本会因重复对象报错，不要盲目重跑）：

```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL
);

CREATE TABLE auth_user (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(50) NOT NULL UNIQUE,
  password_hash VARCHAR(100) NOT NULL,
  enabled BOOLEAN NOT NULL DEFAULT TRUE
);
CREATE TABLE role (id BIGINT PRIMARY KEY AUTO_INCREMENT, code VARCHAR(50) NOT NULL UNIQUE);
CREATE TABLE permission (id BIGINT PRIMARY KEY AUTO_INCREMENT, code VARCHAR(50) NOT NULL UNIQUE);
CREATE TABLE auth_user_role (user_id BIGINT NOT NULL, role_id BIGINT NOT NULL, PRIMARY KEY (user_id, role_id));
CREATE TABLE role_permission (role_id BIGINT NOT NULL, permission_id BIGINT NOT NULL, PRIMARY KEY (role_id, permission_id));

INSERT INTO role (code) VALUES ('ADMIN'), ('VIEWER');
INSERT INTO permission (code) VALUES ('user:read'), ('user:write'), ('ai:ask');
INSERT INTO role_permission (role_id, permission_id)
SELECT r.id, p.id FROM role r JOIN permission p
WHERE r.code = 'ADMIN' OR (r.code = 'VIEWER' AND p.code IN ('user:read', 'ai:ask'));
```

账号密码使用 BCrypt 摘要入库，可用 `LAB_PASSWORD=你的密码 mvn -Dtest=PasswordHashTest test` 生成 `LAB_HASH=`，再插入 `auth_user` 并关联角色。

## 启动

后端（工作目录必须是 `backend`，以便读取 `knowledge/course.txt`）：

```powershell
cd C:\work\user-lab\backend
$env:DB_USER='labuser'; $env:DB_PASSWORD='<数据库密码>'
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create(); $rng.GetBytes($bytes); $rng.Dispose()
$env:JWT_SECRET_B64 = [Convert]::ToBase64String($bytes)
$env:LLM_URL='https://服务商域名/v1/chat/completions'
$env:LLM_MODEL='模型名'; $env:LLM_API_KEY='你的 Key'
mvn spring-boot:run
```

前端：

```powershell
cd C:\work\user-lab\frontend
npm ci
npm run dev -- --port 5173 --strictPort
```

浏览器打开 http://localhost:5173 。

## 测试

- 后端：`mvn test`（`PasswordHashTest`、`PromptSdkTest` 默认跳过）
- 构建：`mvn clean package`、`npm run build`

> 说明：实验指南给出的 `com.openai:openai-java:4.103.0` 在 Maven Central 不存在，本项目使用最接近的 `4.105.0`（测试范围依赖）。真实模型问答需要自行填写 `LLM_URL/LLM_MODEL/LLM_API_KEY`；项目内置的检索是字符二元组哈希向量，不是语义 embedding，哈希碰撞可能使无关问题命中片段。
