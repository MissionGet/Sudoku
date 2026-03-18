# MissionGet 证据提交功能设计

**日期：** 2026-03-19
**状态：** 已确认

---

## 背景

当前任务流程缺少乙方"提交成果"环节，乙方接单后直接进入甲方可确认状态，流程不完整。实际业务中任务类型多样（线上/线下），需要乙方能提交多种形式的证据，甲方能逐条审核。

---

## 一、任务状态机

```
in_progress (进行中)
    ↓ 乙方提交证据
evidence_review (证据审核中)
    ↓ 甲方审核
    ├─ 通过 → 证据状态 marked as approved
    └─ 打回 → 乙方重新提交 → evidence_review（循环）
    ↓ 所有证据 approved + 乙方点击"申请结项"
    ↓ 甲方最终确认
completed (已完成)
```

**说明：**
- `in_progress` 状态不变，乙方操作从"直接完成"改为"提交证据"
- `requires_evidence = false` 时走原有流程（向后兼容）
- `evidence_review` 是任务子状态，不改变 missions 表中的 status 字段

---

## 二、数据模型

### 2.1 新增 `evidence_submissions` 表

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER | 主键，自增 |
| mission_id | INTEGER | 关联任务 ID |
| submitter_id | INTEGER | 提交人（乙方 userId） |
| type | TEXT | `text` / `image` / `file` |
| content | TEXT | 文字内容 / 图片URL / 文件URL |
| note | TEXT | 说明文字（可选） |
| status | TEXT | `pending` / `approved` / `rejected` |
| reviewer_id | INTEGER | 审核人（甲方 userId） |
| feedback | TEXT | 打回理由（reject 时必填） |
| created_at | DATETIME | 提交时间 |
| reviewed_at | DATETIME | 审核时间 |

### 2.2 `missions` 表新增字段

| 字段 | 类型 | 说明 |
|------|------|------|
| requires_evidence | BOOLEAN | 是否要求提交证据 |
| allow_process_notes | BOOLEAN | 是否允许过程记录 |
| evidence_types | TEXT | 逗号分隔：`text,image,file` |
| require_final_review | BOOLEAN | 是否要求甲方最终确认结项（默认 true） |

---

## 三、API 设计

### 3.1 乙方提交证据
```
POST /api/missions/:id/evidence
Auth: Bearer Token（乙方身份）
Body: {
  type: "text" | "image" | "file",
  content: string,   // 文字内容 / 图片URL / 文件URL
  note?: string      // 可选说明
}
Response: { id, mission_id, type, content, note, status: "pending", created_at }
```

### 3.2 获取任务证据列表
```
GET /api/missions/:id/evidence
Auth: Bearer Token（甲乙双方均可）
Response: [{ id, mission_id, submitter_id, type, content, note, status, feedback, created_at, reviewed_at }]
```

### 3.3 甲方审核证据
```
POST /api/missions/:id/evidence/:evidenceId/review
Auth: Bearer Token（甲方身份）
Body: {
  action: "approve" | "reject",
  feedback?: string   // reject 时必填
}
Response: { id, status: "approved"|"rejected", feedback, reviewed_at }
Error: 400 { error: "打回必须填写理由" }
```

### 3.4 乙方申请结项
```
POST /api/missions/:id/apply-complete
Auth: Bearer Token（乙方身份）
Precondition: 该任务所有 evidence.status === "approved"
Error: 400 { error: "存在未审核或未通过的证据" }
Response: { message: "已申请结项，等待甲方最终确认" }
```

### 3.5 甲方最终确认
```
POST /api/missions/:id/confirm-complete
Auth: Bearer Token（甲方身份）
Logic: 释放 escrow 资金给乙方，扣除 1% 手续费，任务状态改为 completed
Response: { message: "任务完成，赏金已发放", netAmount, fee }
```

### 3.6 发布任务时设置证据要求（扩展）
```
POST /api/missions
Body: {
  title, description, bounty, deadline, tags,
  requires_evidence: boolean,          // 默认 false
  allow_process_notes: boolean,        // 默认 true
  evidence_types: ["text","image","file"]  // 默认 ["text","image","file"]
}
```

---

## 四、前端交互

### 4.1 发布任务页（`mission-detail.html` 或新建发布页）

新增「交付要求」区块：
- 开关：`requires_evidence` — 是否要求乙方提交证据
- 多选：`evidence_types` — 勾选允许的证据类型（文字/图片/文件）
- 开关：`allow_process_notes` — 允许乙方在任务进行中随时提交过程证据

### 4.2 工作界面（`work-interface.html`）- 乙方侧

- 证据提交面板：Tab 切换（文字 / 图片 / 文件）
  - 文字：文本框输入
  - 图片：URL 输入（支持多张）
  - 文件：URL 输入
- 已提交证据列表：每条显示类型、内容、审核状态
  - `pending`：黄色等待图标
  - `approved`：绿色通过图标
  - `rejected`：红色打回图标 + 高亮显示 feedback 理由
- 「申请结项」按钮：所有 evidence approved 后才可点击，否则禁用并提示

### 4.3 任务详情页（`mission-detail.html`）- 甲方侧

- 实时展示乙方提交的每条证据（图片渲染 / 文字显示 / 文件链接）
- 每条证据下方：「✓ 通过」「✗ 打回」按钮
- 打回操作弹出 Modal：要求填写理由（必填，字数不限）
- 证据列表头部显示进度：「3/5 已通过」
- 所有证据 approved 后显示「最终确认」按钮
- 点击「最终确认」→ 执行资金释放 → 任务完成

---

## 五、向后兼容

- `requires_evidence = false` 或该字段不存在时：走原有流程
- 历史任务（无 evidence_types 字段）：默认支持所有三种类型
- API 保持一致，无需额外版本标识

---

## 六、实现优先级

**Phase 1（MVP）：**
- [ ] 数据库新增 evidence_submissions 表
- [ ] 后端 5 个新 API 接入
- [ ] 工作界面证据提交 + 状态展示
- [ ] 甲方审核 UI + 打回理由必填

**Phase 2（完善）：**
- [ ] 发布任务页证据要求配置
- [ ] 过程记录实时推送（可选 WebSocket）
- [ ] 证据审核通知

---

**确认人：** User
**日期：** 2026-03-19
