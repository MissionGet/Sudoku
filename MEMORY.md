# MissionGet 项目设计规范

## 当前进度 (2026-03-17)

### 已完成
- UI 页面设计 (14个页面)
- 任务大厅已连后端 API
- 登录页面已连后端 API
- 我的任务已连后端 API（已接任务/已发布任务）
- 角色面板已连后端 API (/api/profile)
- 排行榜已连后端 API (/api/leaderboard)
- 任务详情页已对接API
- 接任务功能（任务大厅→详情页→工作界面）
- 工作界面（任务打勾、提交完成）
- 钱包功能（余额查询、充值、提现）
- 商城功能（余额对接、购买）
- 消息中心（消息列表、已读标记）
- 每日签到（签到功能、连续签到）
- 设置页面（用户信息、退出登录）
- 管理后台（admin.html）

### 新增功能 (2026-03-17)

#### 后端 API
- 签到接口：`POST /api/checkin`, `GET /api/checkin/status`
- 消息接口：`GET /api/messages`, `POST /api/messages/:id/read`, `GET /api/messages/unread`
- 资金流转：`POST /api/wallet/withdraw`, `GET /api/wallet/transactions`, `GET /api/wallet/escrow`
- 平台收入：`GET /api/platform-revenue`
- 任务聊天：`GET /api/missions/:id/chat`, `POST /api/missions/:id/chat`

#### 前端功能
- 签到数据持久化到后端
- 消息已读状态同步后端
- 商城购买后自动刷新余额
- 工作界面完成动画
- 任务详情页/工作界面增加甲乙双方聊天功能
- 钱包页面：充值/提现/交易记录/托管金额连接后端
- 管理后台新增平台收入板块（1%手续费统计）

### 页面清单 (missionget-mvp/frontend/)
| 页面 | 文件 | 状态 |
|------|------|------|
| 首页 | index.html | ✅ |
| 登录 | login.html | ✅ 已连API |
| 任务大厅 | bounty-board-apple.html | ✅ 已连API |
| 我的任务 | my-missions.html | ✅ 已连API |
| 角色面板 | character.html | ✅ 已连API |
| 每日签到 | checkin.html | ✅ 已连API |
| 排行榜 | leaderboard.html | ✅ 已连API |
| 钱包 | wallet.html | ✅ 已连API |
| 商城 | shop.html | ✅ 已连API |
| 消息中心 | messages.html | ✅ 已连API |
| 设置 | settings.html | ✅ 已连API |
| 任务详情 | mission-detail.html | ✅ 已连API |
| 工作界面 | work-interface.html | ✅ 新增 |
| 管理后台 | admin.html | ✅ 新增 |

### 待办
- 测试优化

### 证据提交功能 (2026-03-19)

**设计文档：** `docs/plans/2026-03-19-evidence-submission-design.md`

**功能概述：** 乙方提交证据（文字/图片/文件）→ 甲方逐条审核 → 全部通过后申请结项 → 甲方最终确认 → 赏金释放

**核心流程：**
```
in_progress → 乙方提交证据 → evidence_review → 甲方审核（通过/打回+理由）
→ 乙方重新提交（循环）→ 乙方申请结项 → 甲方最终确认 → completed
```

**新增 API：**
- `POST /api/missions/:id/evidence` — 乙方提交证据
- `GET /api/missions/:id/evidence` — 获取证据列表
- `POST /api/missions/:id/evidence/:evidenceId/review` — 甲方审核
- `POST /api/missions/:id/apply-complete` — 乙方申请结项
- `POST /api/missions/:id/confirm-complete` — 甲方最终确认

**待实现（Phase 1）：**
- [ ] 后端：数据库新增 evidence_submissions 表
- [ ] 后端：5 个新 API 接入
- [ ] 前端：工作界面证据提交 + 状态展示
- [ ] 前端：甲方审核 UI + 打回理由必填

---

## 最近更新 (2026-03-17 22:45)
- 新增管理后台（admin.html）：数据概览、用户管理、提现管理、任务管理、系统日志
- 排行榜连后端

### 后端 API
- 运行在 http://localhost:3001
- 前端静态服务 http://localhost:8080
- 测试账号: tech@demo.com / demo123

**北京觅深科技有限公司**
- 深圳市人工智能行业协会副会长单位
- App：MissionGet（已上线华为应用市场）

### 企业介绍

MissionGet 是北京觅深科技打造的下一代人机业务协作平台。平台聚焦"一人公司"（OPC）群体，填补 AI 工具爆发时代的工作源头缺口——用户可在平台上一站式获取需求、完成交付，也可将专业任务拆分委派给更专业的用户，实现需求流转与协作分包，打造完整的工作闭环。

### 公司主营业务

**主营业务**
MissionGet 平台为"一人公司"（OPC）及超级个体提供需求一站式服务：用户可获取真实需求、在平台完成交付，也可将专业任务拆分委派给更专业的用户，实现需求流转与协作分包。

**核心优势**
- 工作源头平台 — 填补 AI 工具爆发时代的需求缺口，成为用户获取工作的第一入口
- 一站式交付 — 从需求获取到完成交付，全流程在平台内完成
- 任务分发机制 — 支持任务拆分与委派，让专业的人做专业的事，形成供需流转生态
- AI 生产力集成 — 深度融合 OpenClaw 等前沿 AI 工具作为生产力助手
- 游戏化激励机制 — 任务大厅、角色成长、签到奖励、排行榜等设计
- 数字人民币结算 — 实时到账，保障收益安全
- 区块链确权 — 劳动成果永久存证，权益有保障

---

## UI 设计风格

### 字体
- **标题**: Orbitron (科幻感)
- **正文**: Noto Sans SC

### 配色方案
```
--primary: #00ff88 (霓虹绿)
--secondary: #00ccff (科技蓝)
--accent: #ff3366 (警告粉)
--gold: #ffaa00 (金币橙)
--bg-dark: #0a0a0f (深空黑)
--bg-card: #151520 (卡片背景)
--text-primary: #ffffff
--text-secondary: rgba(255,255,255,0.6)
--text-muted: rgba(255,255,255,0.3)
```

### 视觉特效
- 扫描线效果 (scanline)
- 网格背景 (grid pattern)
- 霓虹发光边框 (glow)
- 玻璃拟态卡片 (glassmorphism)
- 角落装饰框 (corner brackets)

### 组件规范

#### 任务卡片
- 难度徽章 + HP血条
- 赏金金额 (¥) + 经验值 (EXP)
- 标签 + 截止日期
- 悬停发光效果

#### 玩家信息栏
- 头像 (圆形渐变)
- 等级 + XP进度条

#### 筛选按钮
- 大写字母
- 选中状态发光边框

#### Modal弹窗
- 左侧装饰线
- 属性面板 (赏金/EXP/时间)
- 大号 Accept 按钮

## 签到奖励体系

### 每日奖励
- ⭐ 经验+50%

### 累计签到奖励
| 天数 | 奖励 | 类型 |
|------|------|------|
| 3天 | 🎨 头像框 | 道具 |
| 7天 | 👑 7天VIP | VIP |
| 14天 | ⚡ 优先派单 | 特权 |
| 30天 | 🎫 线下活动 | 特殊 |
| 60天 | 🏠 主页定制 | 特殊 |
| 90天 | 🎁 实物礼盒 | 特殊 |

## 界面文件清单

| 页面 | 文件名 | 说明 |
|------|--------|------|
| 首页 | `index.html` | Demo导航入口 |
| 任务大厅 | `bounty-board-apple.html` | 赏金任务列表 |
| 我的任务 | `my-missions.html` | 已接任务/已发布任务 |
| 角色面板 | `character.html` | 玩家信息/技能/成就 |
| 任务详情 | `mission-detail.html` | 单个任务详情 |
| 排行榜 | `leaderboard.html` | 全球排名 |
| 钱包 | `wallet.html` | 收入/提现/交易记录 |
| 商城 | `shop.html` | 实物商品兑换 |
| 每日签到 | `checkin.html` | 签到奖励系统 |
| 消息中心 | `messages.html` | 系统通知/对话 |
| 设置 | `settings.html` | 账户/通知/隐私/安全 |

### 页面关系
- 右上角固定导航：🏠 首页 📋 我的任务 💬 消息
- 任务流：任务大厅 → 任务详情
- 我的任务：已接任务 / 已发布任务

## 技术栈
- React 18 (CDN)
- 纯 CSS-in-JS 样式
- 单文件 HTML，可直接在浏览器打开
- 位置：`missionget-mvp/frontend/`

## 宣传视频 (promo-video.html)

### 最新状态 (2026-03-19)
- 8个场景，最后一页文案"开启未来工作新范式"字体放大(1.8rem)，与其他文字同时出现
- 文件：`missionget-mvp/frontend/promo-video.html`
- 在线地址：https://missionget.github.io/Demo/missionget-mvp/frontend/promo-video.html
- **GitHub 仓库注意**：push 用 remote `demo`（Demo仓库），不要推到 `origin`（Sudoku仓库）
- 验证内容：用 Node.js `https.get` 拉 raw.githubusercontent.com 检查

### 待优化方向
- 结尾加 CTA 按钮、露出信任关键词（数字人民币/区块链确权）
- Scene 2/5 话术优化、加信任背书数据

---

## 最近更新 (2026-03-18 12:47)

### 宣传视频制作完成
- 文件位置：`missionget-mvp/frontend/promo-video.html`
- 访问地址：http://localhost:8080/promo-video.html

**视频内容（8个场景）：**
| 场景 | 内容 |
|------|------|
| 0 | 标题：MISSIONGET - 一个人的公司 |
| 1 | 痛点：AI工具多但工作从哪里来 |
| 2 | 首页 + 发现MissionGet |
| 3 | 任务大厅 + 选择任务 |
| 4 | 工作界面 + 任务进行中 |
| 5 | 钱包 + 收入秒到账 |
| 6 | 角色面板 + 等级提升 |
| 7 | 结尾slogan：工作·找MissionGet |

**功能：**
- 自动播放，带进度条
- 右下角音乐按钮（点击播放/静音）
- 点击屏幕切换下一场景

**导出为视频：**
- 方案1：按 Win+G 用Xbox录屏
- 方案2：手动屏幕录制

---

## 最近更新 (2026-03-17 23:35)
- 角色面板恢复旧版本 (character.html)
- 新增平台收入板块：甲方确认任务后自动扣1%手续费，管理后台可查看收入统计
- 优化签到/消息/商城/设置/工作界面
- my-missions.html 接入后端 API
- 新增任务聊天功能：任务详情页和工作界面增加沟通按钮，甲乙双方可实时聊天

## ������� (2026-03-19 02:10)
### Workspace ������
- ɾ�� workspace ��Ŀ¼ 13���ظ�HTML��25+��Ƶ�ű���������Ƶ/ҳ��� 80+ �ļ�
- �޸� promo-video.html 4��CDN��ͼʧЧ���⣬��Ϊ�������·��
- ���� screenshots/02-bounty-board.png �� frontend/
- ͬ�� 13�Ž�ͼͳһ�� frontend/screenshots/
- ɾ����Ŀ¼���� screenshots/��ffmpeg.exe��ffmpeg.zip

### ������������
- promo-video.html ���� GitHub CDN ��ͼ��9��URL��ʧЧ��CDN 404��
- ȫ����Ϊ screenshots/ �������·��

### MiniMax M2.7 ����
- ģ���ѷ��������� minimaxi.com ȷ�ϣ�
- ����� openclaw.json��
  1. �� minimax-portal provider ���� MiniMax-M2.7 �� MiniMax-M2.7-highspeed
  2. �� minimax (CN) provider ���� MiniMax-M2.7
  3. agents.defaults.model.primary ��Ϊ minimax-portal/MiniMax-M2.7-highspeed
  4. ���� agents.defaults.models alias
