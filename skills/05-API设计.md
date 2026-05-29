---
name: API设计
description: RESTful API 设计规范，保证接口的一致性和可维护性
metadata:
  trigger: 设计新 API 接口时
  author: SCL339
---

# RESTful API 设计规范

## 规则

1. **资源命名** — 使用名词复数形式：`/api/v1/users` 而不是 `/api/v1/getUser`
2. **HTTP 动词语义** — GET 查询、POST 创建、PUT 全量更新、PATCH 部分更新、DELETE 删除
3. **版本控制** — URL 路径包含版本号：`/api/v1/` 或请求头 `Accept: application/vnd.api+json;version=1`
4. **统一响应格式** — 所有响应遵循统一结构：`{ code, message, data, meta }`
5. **分页规范** — 列表接口必须支持分页：`?page=1&page_size=20`，响应包含 `total/pages/has_next`
6. **过滤与排序** — 使用查询参数过滤：`?status=active&sort=-created_at`（负号表示降序）
7. **错误处理** — 使用 HTTP 状态码表示语义，响应中包含详细错误信息
8. **输入验证** — 所有输入参数必须在入口处验证，返回 400 Bad Request
9. **HATEOAS** — 响应中包含相关资源的链接，增强 API 的可发现性
10. **幂等性** — PUT/DELETE 操作必须幂等，同一请求多次执行结果相同
11. **字段选择** — 支持 `?fields=id,name,email` 让客户端选择返回字段
12. **批量操作** — 使用 `POST /api/v1/batch` 或 `?bulk=true` 进行批量操作
13. **速率限制** — 响应头包含 `X-RateLimit-Limit/X-RateLimit-Remaining/X-RateLimit-Reset`
14. **API 文档** — 使用 OpenAPI 3.0 规范编写文档，保持与实际接口同步
15. **向后兼容** — 新增字段不破坏旧客户端；破坏性变更必须升版本号

## 示例

### 统一响应格式

```javascript
// 统一响应工具函数
class ApiResponse {
  static success(data, meta = {}) {
    return {
      code: 0,
      message: '成功',
      data,
      meta,
      timestamp: Date.now(),
    };
  }

  static created(data) {
    return {
      code: 0,
      message: '创建成功',
      data,
      timestamp: Date.now(),
    };
  }

  static error(status, message, details = null) {
    return {
      code: status,
      message,
      data: null,
      error: details ? { details } : undefined,
      timestamp: Date.now(),
    };
  }
}

module.exports = ApiResponse;
```

### RESTful 路由设计

```javascript
const express = require('express');
const router = express.Router();

// 用户资源 - 完整的 RESTful 接口

// GET /api/v1/users?page=1&page_size=20&status=active&sort=-created_at
router.get('/users', async (req, res) => {
  const { page = 1, page_size = 20, sort = '-created_at', ...filters } = req.query;

  // 参数验证
  const pageNum = parseInt(page);
  const pageSize = Math.min(parseInt(page_size), 100);
  if (pageNum < 1 || pageSize < 1) {
    return res.status(400).json(
      ApiResponse.error(400, '分页参数无效')
    );
  }

  const result = await userService.list({
    page: pageNum,
    pageSize,
    sort,
    filters,
  });

  res.json(ApiResponse.success(result.data, {
    page: pageNum,
    page_size: pageSize,
    total: result.total,
    pages: Math.ceil(result.total / pageSize),
    has_next: pageNum * pageSize < result.total,
  }));
});

// GET /api/v1/users/:id
router.get('/users/:id', async (req, res) => {
  const { id } = req.params;
  if (!Number.isInteger(Number(id))) {
    return res.status(400).json(ApiResponse.error(400, '用户ID格式无效'));
  }

  const user = await userService.findById(id);
  if (!user) {
    return res.status(404).json(ApiResponse.error(404, '用户不存在'));
  }

  res.json(ApiResponse.success(user));
});

// POST /api/v1/users
router.post('/users', async (req, res) => {
  const { error, value } = createUserSchema.validate(req.body);
  if (error) {
    return res.status(400).json(
      ApiResponse.error(400, '输入验证失败', error.details)
    );
  }

  const user = await userService.create(value);
  res.status(201).json(ApiResponse.created(user));
});

// PATCH /api/v1/users/:id  - 部分更新
router.patch('/users/:id', async (req, res) => {
  const { id } = req.params;
  const { error, value } = updateUserSchema.validate(req.body);
  if (error) {
    return res.status(400).json(
      ApiResponse.error(400, '输入验证失败', error.details)
    );
  }

  const user = await userService.update(id, value);
  if (!user) {
    return res.status(404).json(ApiResponse.error(404, '用户不存在'));
  }

  res.json(ApiResponse.success(user));
});

// DELETE /api/v1/users/:id  - 幂等，重复删除返回相同结果
router.delete('/users/:id', async (req, res) => {
  const { id } = req.params;
  await userService.delete(id); // 内部处理已删除的情况
  res.json(ApiResponse.success(null));
});
```

### OpenAPI 3.0 文档片段

```yaml
openapi: 3.0.0
info:
  title: 用户服务 API
  version: 1.0.0
paths:
  /api/v1/users:
    get:
      summary: 获取用户列表
      parameters:
        - name: page
          in: query
          schema: { type: integer, default: 1 }
        - name: page_size
          in: query
          schema: { type: integer, default: 20, maximum: 100 }
        - name: sort
          in: query
          schema: { type: string, example: '-created_at' }
        - name: status
          in: query
          schema: { type: string, enum: [active, inactive, deleted] }
      responses:
        '200':
          description: 用户列表
          content:
            application/json:
              schema:
                type: object
                properties:
                  code: { type: integer, example: 0 }
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
                  meta:
                    type: object
                    properties:
                      page: { type: integer }
                      total: { type: integer }
                      has_next: { type: boolean }
```

## HTTP 状态码速查

| 状态码 | 含义 | 使用场景 |
|--------|------|---------|
| 200 | OK | GET/PUT/PATCH 成功 |
| 201 | Created | POST 创建资源成功 |
| 204 | No Content | DELETE 成功，无返回体 |
| 301 | Moved | 资源迁移到新 URL |
| 400 | Bad Request | 参数验证失败 |
| 401 | Unauthorized | 未登录或 Token 过期 |
| 403 | Forbidden | 无权限 |
| 404 | Not Found | 资源不存在 |
| 409 | Conflict | 资源冲突（如重复创建） |
| 422 | Unprocessable | 业务逻辑验证失败 |
| 429 | Too Many | 触发速率限制 |
| 500 | Internal Error | 服务器内部错误 |

## 检查清单

- [ ] URL 是否使用名词复数且小写？
- [ ] HTTP 方法选择是否正确（GET/POST/PUT/PATCH/DELETE）？
- [ ] 是否包含 API 版本号？
- [ ] 响应格式是否统一？
- [ ] 列表接口是否支持分页、过滤、排序？
- [ ] 输入参数是否经过验证？
- [ ] 错误响应是否包含有意义的错误信息？
- [ ] 是否有速率限制策略？
- [ ] API 文档是否与实现同步更新？
- [ ] 破坏性变更是否升了版本号？
