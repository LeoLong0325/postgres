# 数据库管理工具前后端交互示例

这个示例展示了数据库管理工具如何实现前后端交互，特别是 SQL 执行的完整流程。

## 架构说明

### 前端 (frontend.html)
- 提供 SQL 编辑器界面
- 使用 Fetch API 发送请求
- 展示查询结果表格
- 处理错误信息

### 后端 (backend.js)
- Express.js 服务器
- PostgreSQL 连接池管理
- SQL 执行和结果处理
- 安全性控制（权限、超时等）

## 交互流程

1. **用户输入 SQL**
   - 在前端 SQL 编辑器中输入查询语句

2. **前端发送请求**
   ```javascript
   POST /api/execute-sql
   {
     "sql": "SELECT * FROM users",
     "database": "testdb",
     "schema": "public"
   }
   ```

3. **后端处理**
   - 验证用户身份和权限
   - 从连接池获取数据库连接
   - 执行 SQL 语句
   - 格式化查询结果

4. **返回响应**
   ```javascript
   {
     "success": true,
     "data": {
       "rows": [...],
       "fields": [...],
       "executionTime": 23
     }
   }
   ```

5. **前端展示结果**
   - 解析响应数据
   - 生成表格展示结果
   - 显示执行时间等信息

## 安全措施

1. **身份验证**: JWT token 验证
2. **权限控制**: 基于用户角色的 SQL 操作限制
3. **SQL 注入防护**: 参数化查询
4. **超时控制**: 防止长时间运行的查询
5. **错误处理**: 避免暴露敏感信息

## 运行示例

1. 安装依赖：
   ```bash
   npm install
   ```

2. 配置数据库连接（修改 backend.js 中的连接参数）

3. 启动后端服务：
   ```bash
   npm start
   ```

4. 在浏览器中打开 frontend.html

## 扩展功能

实际的数据库管理工具还包括：
- WebSocket 支持实时查询进度
- 查询历史记录
- SQL 自动补全
- 表结构可视化编辑
- 数据导入导出
- 批量 SQL 执行
- 事务管理
- 查询计划分析