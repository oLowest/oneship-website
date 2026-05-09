# Oneship Website

> 一站式跨境电商代发货服务公司官网，支持中英双语。

![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 项目简介

Oneship 是一个虚构的跨境电商代发货服务公司官网，参考 [DayOne Fulfillment](https://www.dayonefulfillment.com/) 的设计风格，使用 Next.js 14 静态导出架构构建。

### 核心功能

- 🌐 **中英双语** — 支持 `/zh` 和 `/en` 路由切换
- 📱 **响应式设计** — 适配桌面端、平板、手机
- 🎨 **现代 UI** — 深蓝 + 橙色品牌配色，CSS 动画效果
- ⚡ **静态导出** — 纯静态 HTML，可部署到任意静态托管
- 📄 **3 个页面** — 首页、关于我们、联系我们

### 页面结构

| 路由 | 页面 | 说明 |
|------|------|------|
| `/` | 根路径 | 自动重定向到 `/zh` |
| `/zh` | 中文首页 | 默认语言 |
| `/en` | 英文首页 | — |
| `/zh/about` | 关于我们 | 公司介绍、发展历程 |
| `/en/about` | About Us | — |
| `/zh/contact` | 联系我们 | 报价表单、FAQ |
| `/en/contact` | Contact | — |

---

## 🛠 技术栈

| 类别 | 技术 | 版本 | 说明 |
|------|------|------|------|
| 框架 | Next.js | 14.2 | App Router + 静态导出 |
| 语言 | TypeScript | 5.x | 类型安全 |
| 样式 | Tailwind CSS | 4.x | 原子化 CSS |
| 图标 | Lucide React | 0.378 | 轻量级 SVG 图标 |
| 工具 | clsx | 2.x | 条件类名合并 |
| 国际化 | 自定义方案 | — | 轻量级 i18n |

---

## 📁 项目结构

```
oneship-website/
├── src/
│   ├── app/
│   │   ├── [locale]/               # 动态语言路由
│   │   │   ├── layout.tsx          # 语言布局（Header + Footer）
│   │   │   ├── page.tsx            # 首页
│   │   │   ├── about/
│   │   │   │   └── page.tsx        # 关于我们
│   │   │   └── contact/
│   │   │       └── page.tsx        # 联系我们
│   │   ├── globals.css             # 全局样式 + CSS 动画
│   │   ├── layout.tsx              # 根布局（字体、meta）
│   │   ├── not-found.tsx           # 自定义 404 页面
│   │   └── page.tsx                # 根路径重定向
│   ├── components/
│   │   ├── home/                   # 首页组件
│   │   │   ├── HeroSection.tsx     # Hero 区域
│   │   │   ├── PlatformLogos.tsx   # 平台 Logo 滚动
│   │   │   ├── StatsCounter.tsx    # 数据统计
│   │   │   ├── ServiceProcess.tsx  # 服务流程（6步）
│   │   │   ├── CoreServices.tsx    # 核心服务（6项）
│   │   │   ├── TargetCustomers.tsx # 目标客户（4类）
│   │   │   ├── WhyChooseUs.tsx     # 选择理由（6项）
│   │   │   ├── Testimonials.tsx    # 客户评价（3条）
│   │   │   └── CTASection.tsx      # CTA 行动号召
│   │   ├── about/
│   │   │   └── AboutPage.tsx       # 关于我们页面
│   │   ├── contact/
│   │   │   └── ContactPage.tsx     # 联系我们页面
│   │   ├── layout/
│   │   │   ├── Header.tsx          # 顶部导航（滚动变色）
│   │   │   └── Footer.tsx          # 底部信息
│   │   └── ui/
│   │       ├── Button.tsx          # 按钮组件
│   │       ├── Card.tsx            # 卡片组件
│   │       └── SectionHeading.tsx  # 区块标题
│   ├── lib/
│   │   └── i18n.ts                 # 国际化工具函数
│   ├── messages/
│   │   ├── zh.json                 # 中文翻译
│   │   └── en.json                 # 英文翻译
│   └── types/
│       └── global.d.ts             # 全局类型声明
├── .gitignore
├── next.config.mjs                 # Next.js 配置
├── postcss.config.js               # PostCSS 配置
├── tsconfig.json                   # TypeScript 配置
└── package.json
```

---

## 🚀 快速开始

### 环境要求

- Node.js 18+
- npm 或 pnpm

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

访问 [http://localhost:3000](http://localhost:3000)

### 构建静态文件

```bash
npm run build
```

构建产物输出到 `out/` 目录，可部署到任意静态托管服务。

### 预览构建结果

```bash
npx serve out
```

---

## 🎨 设计规范

### 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 主色 | Navy Blue | `#1e3a5f` |
| 主色浅 | Light Navy | `#2d5a8e` |
| 强调色 | Brand Orange | `#f97316` |
| 强调色深 | Dark Orange | `#ea580c` |

### CSS 动画

| 动画 | 效果 | 触发方式 |
|------|------|----------|
| `animate-fade-in` | 从下方渐入 | 页面加载 |
| `animate-fade-in-delay` | 延迟 0.2s 渐入 | 页面加载 |
| `animate-fade-in-delay-2` | 延迟 0.4s 渐入 | 页面加载 |
| `animate-scroll` | 水平无限滚动 | 始终运行 |
| `animate-bounce` | 弹跳 | 始终运行 |

---

## 🌐 国际化

### 工作原理

项目使用自定义轻量级 i18n 方案（非 next-intl），通过 `src/lib/i18n.ts` 实现：

```typescript
import { t, type Locale } from '@/lib/i18n'

// 在服务端组件中使用
t(locale, 'hero.title')  // → "我们采购，我们履约，你来增长"
```

### 添加新翻译

1. 在 `src/messages/zh.json` 和 `src/messages/en.json` 中添加对应的 key-value
2. 在组件中通过 `t(locale, 'namespace.key')` 调用

### 翻译文件结构

```json
{
  "nav": { "home": "首页", "about": "关于我们" },
  "hero": { "title": "...", "subtitle": "..." },
  "services": { "sourcing": { "title": "...", "desc": "..." } },
  "footer": { "description": "...", "copyright": "..." }
}
```

---

## 📦 部署

### Vercel（推荐）

```bash
npm i -g vercel
vercel
```

### Netlify

```bash
npm run build
# 将 out/ 目录上传到 Netlify
```

### Docker

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/out /usr/share/nginx/html
EXPOSE 80
```

### GitHub Pages

```bash
npm run build
# 将 out/ 目录推送到 gh-pages 分支
```

---

## 🔮 后期扩展计划

### 运费计算器

- 前端：新增 `/[locale]/calculator` 页面
- 后端：Python FastAPI + PostgreSQL 存储运费表
- API：`POST /api/v1/shipping/calculate`

### 用户注册/登录

- 后端：JWT + OAuth2 认证
- 前端：新增 `/[locale]/login` 和 `/[locale]/register` 页面
- API：`POST /api/v1/auth/register`、`POST /api/v1/auth/login`

### 管理后台（Excel 上传运费）

- 后端：openpyxl 解析 Excel 文件
- 前端：新增 `/[locale]/admin` 管理页面
- API：`POST /api/v1/admin/shipping-rates/upload`

### 技术架构（扩展后）

```
┌─────────────────────────────────────────────┐
│              Docker Compose                  │
├──────────┬──────────┬───────────┬───────────┤
│  Nginx   │ Frontend │  Backend  │ PostgreSQL│
│ (反向代理) │ (Next.js)│ (FastAPI) │  (数据库)  │
└──────────┴──────────┴───────────┴───────────┘
```

---

## 🔧 优化建议

### P0 - 必须修复

| 问题 | 涉及文件 | 说明 |
|------|----------|------|
| `<html>` 缺少 `lang` 属性 | `layout.tsx` | 严重影响 SEO 和屏幕阅读器 |
| `<Link>` 嵌套 `<Button>` | `Button.tsx` | 无效 HTML，a11y 问题 |
| 页面缺少 `generateMetadata` | `AboutPage.tsx` 等 | 子页面无法设置独立 meta |
| 联系表单无后端处理 | `ContactPage.tsx` | 表单提交无效果 |

### P1 - 高优先级

| 问题 | 涉及文件 |
|------|----------|
| Footer i18n 不一致（硬编码三元表达式） | `Footer.tsx` |
| Testimonials 评价未国际化 | `Testimonials.tsx` |
| 404 页面语言硬编码为中文 | `not-found.tsx` |
| 根页面缺少浏览器语言检测 | `page.tsx` |
| scroll 事件未节流 | `Header.tsx` |
| 电话/邮箱不是可点击链接 | `Footer.tsx`、`ContactPage.tsx` |
| 缺少 hreflang 和 canonical URL | `layout.tsx` |

### P2 - 中优先级

| 问题 | 涉及文件 |
|------|----------|
| 装饰性图标缺少 `aria-hidden="true"` | 多个组件 |
| PlatformLogos 的 key 重复 | `PlatformLogos.tsx` |
| StatsCounter 名称暗示动画但无实现 | `StatsCounter.tsx` |
| TargetCustomers 未复用 Card 组件 | `TargetCustomers.tsx` |
| 动画未尊重 `prefers-reduced-motion` | `PlatformLogos.tsx` |
| ContactPage 联系信息硬编码 | `ContactPage.tsx` |
| 翻译文件有未使用的 key | `en.json`、`zh.json` |

---

## 📄 License

MIT License

---

## 🔗 相关链接

- **GitHub 仓库**: [https://github.com/oLowest/oneship-website](https://github.com/oLowest/oneship-website)
- **设计参考**: [DayOne Fulfillment](https://www.dayonefulfillment.com/)
- **竞品分析文档**: `competitors-analysis-20-companies.md`
- **网站设计文档**: `oneship-website-design.md`
