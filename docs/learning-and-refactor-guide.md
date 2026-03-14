# Nimbus Keyboards 学习与重构指南（a-trost/nimbus-keyboards）

## 1. 项目全局概览

### 1.1 核心功能与业务目标

`nimbus-keyboards` 是一个以内容驱动（CMS）+ 3D 交互展示 + 在线购买为核心的品牌电商展示站，主要目标是：

- 用沉浸式 3D 场景展示键盘产品卖点（视觉、交互、动效）。
- 通过 Prismic 让运营/内容同学可配置页面内容与模块（Slice）。
- 通过 Stripe Checkout 实现简化的支付闭环（下单 -> 跳转支付 -> 成功页）。

当前仓库呈现的是“营销站 + 单品购买”形态：

- 首页通过 SliceZone 动态组装（Hero、Marquee、ColorChanger、SwitchPlayground、PurchaseButton 等）。
- 前端主打 WebGL/Three.js 场景中的键盘模型动画。
- 支付路径采用服务端路由创建 Stripe Session，前端只触发并跳转。

### 1.2 核心技术栈及作用

- **Next.js 15（App Router）**
  - 负责路由、SSR/SSG、API Route（如 `/api/checkout/[uid]`）。
  - `src/app/page.tsx` 拉取 Prismic 单例文档 `homepage` 并渲染 SliceZone。

- **Prismic（`@prismicio/client`、`@prismicio/next`、`@prismicio/react`）**
  - 内容模型定义：`customtypes/*`（如 `homepage`、`product`、`switch`）。
  - 内容客户端：`src/prismicio.ts` 中 `createClient()`。
  - Slice 渲染：`src/slices/index.ts` + 各 Slice 组件。

- **Three.js + React Three Fiber + Drei**
  - 3D 渲染与交互：`Keyboard`、`Keycap`、`Hero/Scene`。
  - 资产加载：`useGLTF`、`useTexture`。
  - 动效联动：镜头、滚动触发、键帽波浪动画。

- **GSAP + ScrollTrigger**
  - 首页主要动效编排（入场、滚动时序、渐变背景、元素切分动画）。

- **Stripe（`stripe`）**
  - 服务端创建 Checkout Session。
  - 成功页根据 `session_id` 读取支付会话详情。

- **Tailwind CSS 4**
  - 全站样式系统与响应式布局。

- **TypeScript**
  - 为页面、Slice、API 路由提供类型约束（但仍有较大可提升空间，详见重构建议）。

---

## 2. 架构与目录解析

### 2.1 关键目录职责划分

- `src/app`
  - Next.js App Router 入口。
  - 主要包含：
    - `page.tsx`：首页，获取 Prismic `homepage` 并渲染 SliceZone。
    - `success/page.tsx`：支付成功页，服务端读取 Stripe Session。
    - `api/checkout/[uid]/route.ts`：创建 Stripe Checkout Session。
    - `api/preview|exit-preview|revalidate`：Prismic 预览与缓存更新相关。

- `src/components`
  - 可复用 UI 与 3D 组件。
  - 3D 核心：`Keyboard.tsx`、`Keycap.tsx`。
  - 通用 UI：`Navbar`、`Footer`、`FadeIn`、`Bounded` 等。

- `src/slices`
  - Prismic Slice 的前端实现层。
  - `index.ts` 维护 Slice 名称到组件的映射（动态导入）。
  - 子目录如 `Hero`、`PurchaseButton`、`ColorChanger` 等包含 `index.tsx` 与模型定义文件（`model.json`）。

- `customtypes`
  - Prismic Custom Type 模型定义。
  - `product` 中包含 `uid/name/price/image/description`，驱动支付商品数据来源。

- `src/prismicio.ts`
  - Prismic 客户端工厂，统一处理仓库名、fetch 策略、预览支持。

### 2.2 数据流总览（Prismic -> 3D -> Stripe）

#### A. 内容拉取与页面组装

1. 访问 `/`。
2. `src/app/page.tsx` 调用 `createClient().getSingle("homepage")`。
3. 返回内容中的 `slices` 交给 `<SliceZone components={components} />`。
4. `src/slices/index.ts` 按 `slice_type` 动态加载对应 Slice 组件并渲染。

#### B. 3D 模型渲染与交互

1. `Hero/index.tsx` 中 `<Canvas>` 挂载 `Scene`。
2. `Scene.tsx` 使用 `Keyboard` + `Keycap`，通过 R3F 管理渲染循环。
3. `useGLTF/useTexture` 加载模型与贴图。
4. GSAP/ScrollTrigger 根据时间轴与滚动位置驱动键盘位移、旋转、光照、键帽波浪等动画。

#### C. 支付流程

1. 用户点击 `PurchaseButton`。
2. 前端调用 `src/checkout.ts` 的 `checkout()`，POST 到 `/api/checkout/vapor75`。
3. API 路由 `src/app/api/checkout/[uid]/route.ts`：
   - 根据 uid 从 Prismic 读取 `product` 文档。
   - 构造 Stripe `Checkout.SessionCreateParams`。
   - 调用 Stripe SDK 创建 Session 并返回 `session.url`。
4. 前端 `window.location.href = data.url` 跳转到 Stripe Hosted Checkout。
5. 支付后回跳 `/success?session_id=...`，`success/page.tsx` 拉取 Stripe Session 展示订单信息。

---

## 3. 核心实现原理

### 3.1 3D 渲染：`Keyboard` 与 `Keycap`

#### `Keyboard`（`src/components/Keyboard.tsx`）

核心特点：

- 大型 GLTF 键盘资产映射为强类型节点（`nodes`/`materials`）。
- 暴露了大量 `ref`（`KeyboardRefs`）：
  - 主体结构（plate、topCase、weight、screen、knob）
  - 分行 switches/keycaps group
  - 每个按键独立 ref（`keys`）
- 通过 `forwardRef + useImperativeHandle` 将动画控制权交给外部（如 `Hero/Scene`）。
- 使用 `useTexture` 配置贴图属性（`flipY`、`colorSpace`、repeat/wrap）。

可理解为：`Keyboard` 负责“把复杂 3D 对象结构化并暴露可动画句柄”；`Scene` 只管“编排动画逻辑”。

#### `Keycap`（`src/components/Keycap.tsx`）

- 载入单个 keycap 模型（`/keycap.gltf`）。
- 根据 `texture` 索引切换 UV 贴图（1~9）。
- 使用 `Float` 提供悬浮感动效。

注意点：当前每次 render 都会 `new THREE.MeshStandardMaterial()`，这在频繁重渲染下会增加 GC 与 GPU 资源压力，建议改为 `useMemo` 或共享材质池。

#### 关键状态与控制变量（以 `Hero/Scene.tsx` 为例）

- `keyboardGroupRef`：控制整体位姿。
- `keyboardAnimationRef`：拿到 `KeyboardRefs` 后可精细控制各列键帽/轴体。
- `keycapRef`：独立键帽对象用于放大或联动动画。
- `lightIntensityScaler`：通过 GSAP 渐变推进光照。
- `prefersReducedMotion`：根据系统设置降级动画。

### 3.2 内容管理：`prismicio.ts` 与 `slices` 协作

#### `prismicio.ts`

- `repositoryName` 来源：环境变量优先，否则读取 `slicemachine.config.json`。
- `createClient()` 统一封装：
  - 生产环境：`cache: force-cache` + `next.tags=["prismic"]`
  - 开发环境：`revalidate: 5`
- 调用 `enableAutoPreviews` 支持 Prismic 预览。

#### `slices` 机制

- `src/slices/index.ts` 是 Slice 注册表（Slice Machine 自动生成）。
- 页面通过 `SliceZone` 将 CMS 的切片数据路由到对应组件。
- 每个 Slice 的 `model.json` 对应 Prismic 后台字段，`index.tsx` 负责表现层。

这是一个典型的“Headless CMS + 组件化渲染”模式：内容定义在 CMS，表现定义在代码，页面结构由内容驱动动态拼装。

### 3.3 支付流程：API 路由与前端调用

#### 前端

- `src/checkout.ts`：当前固定请求 `/api/checkout/vapor75`。
- 收到后端返回 `{ url }` 后直接重定向。

#### 服务端 API

- `src/app/api/checkout/[uid]/route.ts`：
  - 校验 `uid`。
  - 调 Prismic 查询对应 `product`。
  - 组装 Stripe line item（价格单位为 cents）。
  - 设置 success/cancel URL。
  - 创建 session 并返回 URL。

#### 成功页

- `src/app/success/page.tsx`：
  - 从 `searchParams` 取 `session_id`。
  - Stripe SDK 拉取 session 详情并展示。

当前实现路径简单直接，适合 MVP，但在鲁棒性（参数校验、错误分层、产品多样化）上还有优化空间。

---

## 4. 重构建议与学习路线

### 4.1 当前可优化点（架构 / 类型 / 性能）

#### 架构与可维护性

1. **3D 组件体积过大**
   - `Keyboard.tsx` 文件超大、职责混杂（模型结构 + 贴图 + refs 暴露 + 视图拼装）。
   - 建议拆分为：
     - `keyboard.types.ts`（GLTF/refs 类型）
     - `keyboard.refs.ts`（ref 建立与映射）
     - `keyboard.mesh.tsx`（渲染结构）

2. **支付商品 UID 写死**
   - `checkout()` 固定 `vapor75`，不利于扩展 SKU。
   - 建议改为参数化：`checkout(productUid: string)`。

3. **业务数据与展示耦合**
   - `success/page.tsx` 把拉取 + 展示 + 文案耦在一个大组件里。
   - 可拆 `getOrderDetails()` 与 `SuccessView`。

#### 类型安全

1. **Prismic 字段存在显式强转**（如 `as string/as number`）。
   - 建议引入 runtime 校验（Zod）或更严格的 generated types 使用。

2. **API 返回体无统一 schema**。
   - 建议定义 `{url?: string, error?: string, code?: string}` 的共享类型。

#### 性能与稳定性

1. **`Keycap` 材质重复创建**（每次渲染 new material）。
2. **`Scene.tsx` 中 `window.innerWidth` 直接读取**，存在 SSR/水合风险。
3. **动画与数据结构较重，缺少性能边界**：可考虑减少实时 state 更新频率，或把部分状态放进 refs。
4. **ESLint 警告**：`useEffect` missing dependency（`prefersReducedMotion`）。

### 4.2 分阶段重构计划（理解 -> 测试 -> 小步重构 -> 验证）

下面给你一条可直接执行的路线，尽量“每步可回滚、可验证”。

#### 阶段 0：建立运行基线（1 天）

- 目标：确保你能稳定本地运行并理解关键 env。
- 动作：
  - 梳理 `.env.local` 需求（Prismic、Stripe）。
  - 先跑通 `dev`（允许部分页面降级）。
  - 记录当前 lint/build 状态作为基线。

成功标准：你能解释“哪些错误来自代码，哪些来自缺少密钥配置”。

#### 阶段 1：代码阅读与契约梳理（1~2 天）

- 目标：画清模块边界与输入输出契约。
- 动作：
  - 为 `checkout` 路由写下 I/O 契约：输入 `uid`，输出 `url|error`。
  - 为 `KeyboardRefs` 写结构图（哪些动画依赖哪些 ref）。
  - 为 `SliceZone` 流程补一份内部文档。

成功标准：你能在不看代码时描述主数据流与关键依赖。

#### 阶段 2：先补最小测试（2 天）

- 目标：建立重构护栏。
- 建议优先级：
  1. `checkout` API 路由测试（mock Prismic/Stripe，覆盖成功与错误分支）。
  2. `checkout()` 前端函数测试（成功跳转/异常处理）。
  3. `success` 页面数据解析逻辑单测（session_id 缺失、金额格式化）。

成功标准：至少有“1 条 happy path + 2 条异常路径”自动化测试。

#### 阶段 3：小步重构（3~5 天）

按低风险顺序推进：

1. **参数化支付入口**：`checkout(productUid)`。
2. **抽离 API schema 与错误码**。
3. **拆分 `Keyboard` 文件**（只做搬迁，不改行为）。
4. **`Keycap` 材质 memo 化**。
5. **修复 hook 依赖告警**（保证 lint clean）。

每次仅做一项，配套测试 + lint + build 验证。

成功标准：功能不变，文件复杂度下降，lint 警告减少或清零。

#### 阶段 4：增强与验证（2 天）

- 目标：把“能跑”提升到“可持续迭代”。
- 动作：
  - 加入简单性能观测（首屏帧率、模型加载时长日志）。
  - 加入错误边界与用户提示（支付失败、内容缺失、模型加载失败）。
  - 补充开发文档（环境变量、常见故障、发布前检查表）。

成功标准：新同学可按文档在半天内跑通并改一个小需求。

### 4.3 学习优先级建议（按收益排序）

1. 先学 App Router + Route Handlers（理解服务端边界）。
2. 再学 Prismic Slice 机制（内容驱动页面）。
3. 再深入 R3F/Three 的资源与渲染生命周期。
4. 最后学 Stripe Checkout 与 Webhook 完整支付闭环（本项目目前未见 webhook 实现）。

---

## 附：当前仓库可运行性验证结果（build/lint）

验证时间：2026-03-14（本地 Windows + PowerShell）

### 执行结果摘要

- `npm install`：**PASS（完成）**
  - 存在大量 peer dependency warning：`react@19` 与 `leva` 间接依赖的部分 `@radix-ui/*` 期望 `react@^18`。
  - 结论：当前可安装，但后续升级/CI 可能存在兼容性风险。

- `npm run lint`：**PASS（有警告）**
  - 警告位置：`src/slices/Hero/Scene.tsx:70`
  - 警告内容：`react-hooks/exhaustive-deps`（`useEffect` 缺少 `prefersReducedMotion` 依赖）

- `npm run build`：**FAIL**
  - 编译与类型检查阶段通过，但在收集页面数据时失败。
  - 报错核心：`Neither apiKey nor config.authenticator provided`
  - 影响路由：
    - `/api/checkout/[uid]`
    - `/success`
  - 根因判断：构建时实例化 Stripe 客户端，缺失 `STRIPE_SECRET_KEY` 环境变量导致失败。

### 结论与建议

当前仓库在**未配置 Stripe 密钥时不可完成生产构建**，但 lint 可执行。

建议最小修复路径：

1. 在本地配置 `STRIPE_SECRET_KEY` 后重新执行 build。
2. 为 Stripe 客户端初始化增加“延迟初始化/显式环境变量校验”，避免在无密钥环境下构建阶段直接崩溃。
3. 在 `README` 增加必需环境变量说明，减少新成员上手成本。
