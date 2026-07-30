# meta-boot

`meta-boot` 是一个基于 Spring Boot 和 MCN 的后端项目模板，提供常用的 Web、安全、数据访问、参数校验及服务发现能力。项目内置用户模块，可作为新服务的开发示例。

## 功能特性

- 配置项加解密
- 数据完整性校验
- 特殊字符处理
- XSS 过滤
- 跨域请求支持
- MySQL 自动建库、建表及初始化数据
- Spring Data JPA 数据访问
- Nacos 服务注册与发现
- 参数分组校验和自定义校验
- OpenAPI / Swagger 接口文档

## 技术栈

- Java 17
- Spring Boot
- Spring Cloud Alibaba Nacos
- Spring Data JPA
- Spring Security
- Jakarta Validation
- MySQL
- MapStruct
- Lombok
- Maven

## 环境要求

开始前请准备以下环境：

- JDK 17 或更高版本
- Maven 3.6 或更高版本
- MySQL 8.x
- Nacos（需要服务注册与发现时）

## 快速开始

### 1. 获取项目

```bash
git clone <repository-url>
cd meta-boot
```

### 2. 配置数据库

修改 `src/main/resources/config/application.properties` 中的数据库连接信息：

```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/meta_boot?createDatabaseIfNotExist=true&characterEncoding=utf8&useSSL=false
spring.datasource.username=<your-username>
spring.datasource.password=<your-password>
```

项目默认启用 SQL 初始化：

```properties
spring.sql.init.mode=always
spring.sql.init.platform=mysql
```

应用启动时会执行以下脚本：

- `src/main/resources/db/schema-mysql.sql`：创建数据表
- `src/main/resources/db/data.sql`：写入示例数据

如需使用加密后的数据库凭据，请同步配置 `src/main/resources/config/mcn.properties` 中的加密参数，并妥善保管密钥。

### 3. 启动应用

开发环境可直接运行：

```bash
mvn spring-boot:run
```

也可以先打包再启动：

```bash
mvn clean package
java -jar target/meta-boot.jar
```

应用默认监听 `8080` 端口：

```text
http://localhost:8080
```

Swagger 已默认启用，启动后可访问：

```text
http://localhost:8080/swagger-ui/index.html
```

## 示例接口

项目提供了一个用户模块，包含以下示例接口：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/user/save` | 新增用户 |
| `POST` | `/user/delete/{id}` | 删除用户 |
| `POST` | `/user/update/{id}` | 更新用户 |
| `POST` | `/user/page` | 分页查询用户 |
| `GET` | `/user/get/{id}` | 查询用户详情 |
| `POST` | `/user/upload` | 上传文件 |

新增用户请求示例：

```json
{
  "username": "13800138000",
  "nickname": "示例用户",
  "email": "user@example.com",
  "type": 1,
  "position": "developer",
  "gender": "1",
  "status": "1"
}
```

## 常用配置

主要配置位于 `src/main/resources/config/application.properties`：

| 配置项 | 说明 |
| --- | --- |
| `server.port` | 服务端口 |
| `swagger.enabled` | 是否启用 Swagger |
| `filter.cross.enabled` | 是否启用跨域支持 |
| `param.processor.enabled` | 是否启用特殊字符处理 |
| `global.rule.pattern` | 特殊字符处理规则 |
| `mcn.xss.enabled` | 是否启用 XSS 过滤 |
| `mcn.xss.failed-fast` | 检测到 XSS 内容时是否直接抛出异常 |
| `data.integrity.enabled` | 是否启用数据完整性校验 |
| `spring.profiles.active` | 当前启用的运行环境 |

生产环境配置使用 `prod` Profile。请在部署前通过配置中心、环境变量或外部配置文件覆盖数据库地址、账号、密码及加密密钥，不要在代码仓库中保存生产凭据。

## 项目结构

```text
meta-boot
├─ src/main/java/com/hiekn/metaboot
│  ├─ bean          # 参数、实体、查询条件和对象映射
│  ├─ dao           # 数据访问层
│  ├─ exception     # 错误码定义
│  ├─ rest          # REST API
│  ├─ service       # 业务逻辑
│  └─ validator     # 自定义参数校验
├─ src/main/resources
│  ├─ config        # 应用及 MCN 配置
│  ├─ db            # 数据库初始化脚本
│  └─ error-msg.properties
└─ src/test         # 测试代码
```

## 测试

`pom.xml` 当前默认跳过测试。如需执行测试，请运行：

```bash
mvn test -DskipTests=false
```

测试会连接配置的数据库，并可能执行初始化 SQL，请勿直接使用生产数据库。
