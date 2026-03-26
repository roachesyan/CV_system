# CV管理系统

一个基于 Spring Boot + Vue3 的个人简历管理系统，采用Boss直聘风格设计。

## 技术栈

### 后端
- Spring Boot 3.2+
- Spring Data JPA
- SQLite
- Lombok

### 前端
- Vue 3.4+
- TypeScript
- Vite
- Element Plus
- Pinia
- Vue Router
- Axios

## 项目结构

```
CV_system/
├── frontend/                    # Vue3 前端项目
│   ├── src/
│   │   ├── api/                 # API 请求封装
│   │   ├── components/          # 通用组件
│   │   ├── views/               # 页面组件
│   │   ├── router/              # 路由配置
│   │   ├── stores/              # Pinia 状态管理
│   │   ├── styles/              # 全局样式
│   │   └── types/               # TypeScript 类型定义
│   └── package.json
│
├── backend/                     # Spring Boot 后端项目
│   ├── src/main/java/com/cv/system/
│   │   ├── controller/          # REST API 控制器
│   │   ├── service/             # 业务逻辑层
│   │   ├── repository/          # 数据访问层
│   │   ├── entity/              # 实体类
│   │   ├── dto/                 # 数据传输对象
│   │   └── config/              # 配置类
│   └── pom.xml
│
└── README.md
```

## 快速开始

### 环境要求
- Java 17+
- Maven 3.6+
- Node.js 18+
- npm 或 pnpm

### 启动后端

```bash
cd backend
mvn spring-boot:run
```

后端服务将在 http://localhost:8080 启动

### 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端服务将在 http://localhost:5173 启动

## 功能特性

- 个人信息管理：头像、姓名、联系方式、个人简介
- 学历管理：学校、专业、学历层次、时间范围
- 工作经历管理：公司、职位、工作描述、使用技能
- 简历预览：整合展示所有信息

## API 接口

### 个人信息
- `GET /api/profile` - 获取个人信息
- `PUT /api/profile` - 更新个人信息

### 学历管理
- `GET /api/educations` - 获取学历列表
- `GET /api/educations/{id}` - 获取单个学历
- `POST /api/educations` - 添加学历
- `PUT /api/educations/{id}` - 更新学历
- `DELETE /api/educations/{id}` - 删除学历

### 工作经历
- `GET /api/experiences` - 获取工作经历列表
- `GET /api/experiences/{id}` - 获取单个工作经历
- `POST /api/experiences` - 添加工作经历
- `PUT /api/experiences/{id}` - 更新工作经历
- `DELETE /api/experiences/{id}` - 删除工作经历

## 数据库

使用 SQLite 作为数据库，数据文件为 `backend/cv.db`，首次启动时自动创建。
