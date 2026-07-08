# SuperDesign

### 介绍：

一个专业的前端设计指南技能，用于创建漂亮的现代 UI 界面。

### 功能：

*   UI 组件设计：按钮、卡片、表单、导航等
    
*   落地页制作：营销页面、产品展示页
    
*   仪表盘界面：数据可视化后台
    
*   响应式设计：移动端优先适配
    
*   交互动画：微交互和过渡效果
    

### 使用：

下载：

```markdown
clawhub install superdesign
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/3a3682fa-5320-4859-9cee-a2a2666a7e6a.png)

使用：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/58c9ed98-548a-43b0-ace3-0ed931ade94f.png)

耗时六分实现：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/77906e56-7dad-4bea-a94b-8ae9e6776cca.png)

效果：

附件：《superdesigner.mp4》（见原钉钉文档，未包含在本仓库）

执行过程：

openclaw寻找skill所在位置并读取skill文件

![9eb08ab4-bb48-4567-af17-f8a47a81582f.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/7700ff54-024e-44f3-a90d-a4a2dd375215.png)

任务执行过程：

![eb31fb43-d35c-4f56-8431-2ed1d2a5857f.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/e5a982eb-e4c8-4e68-85f3-8d9853189c39.png)

修改：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/d2347b74-f234-4c36-a191-c5d3bc16ce68.png)

实现过程耗时五分钟：

![ec15c2f7-9505-40f2-8bf9-b707003b6539.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/5d72caed-228e-4afd-bd30-842c90937b9c.png)

修改效果：

附件：《superdesigner\_fix.mp4》（见原钉钉文档，未包含在本仓库）

### 文件分析：

```plaintext
~/.openclaw/workspace/skills/superdesign/
├── SKILL.md              # 主技能文档 (6KB)
└── _meta.json           # 元信息
```

#### skill.md：

```markdown
---
name: frontend-design
description: Expert frontend design guidelines for creating beautiful, modern UIs. Use when building landing pages, dashboards, or any user interface.
metadata: {"clawdbot":{"emoji":"🎨"}}
---

# Frontend Design Skill

Use this skill when creating UI components, landing pages, dashboards, or any frontend design work.

## Design Workflow

Follow this structured approach for UI design:

1. **Layout Design** — Think through component structure, create ASCII wireframes
2. **Theme Design** — Define colors, fonts, spacing, shadows
3. **Animation Design** — Plan micro-interactions and transitions
4. **Implementation** — Generate the actual code

### 1. Layout Design

Before coding, sketch the layout in ASCII format:

```
┌─────────────────────────────────────┐
│         HEADER / NAV BAR            │
├─────────────────────────────────────┤
│                                     │
│            HERO SECTION             │
│         (Title + CTA)               │
│                                     │
├─────────────────────────────────────┤
│   FEATURE   │  FEATURE  │  FEATURE  │
│     CARD    │   CARD    │   CARD    │
├─────────────────────────────────────┤
│            FOOTER                   │
└─────────────────────────────────────┘
```

### 2. Theme Guidelines

**Color Rules:**
- NEVER use generic bootstrap-style blue (#007bff) — it looks dated
- Prefer oklch() for modern color definitions
- Use semantic color variables (--primary, --secondary, --muted, etc.)
- Consider both light and dark mode from the start

**Font Selection (Google Fonts):**
```
Sans-serif: Inter, Roboto, Poppins, Montserrat, Outfit, Plus Jakarta Sans, DM Sans, Space Grotesk
Monospace: JetBrains Mono, Fira Code, Source Code Pro, IBM Plex Mono, Space Mono, Geist Mono
Serif: Merriweather, Playfair Display, Lora, Source Serif Pro, Libre Baskerville
Display: Architects Daughter, Oxanium
```

**Spacing & Shadows:**
- Use consistent spacing scale (0.25rem base)
- Shadows should be subtle — avoid heavy drop shadows
- Consider using oklch() for shadow colors too

### 3. Theme Patterns

**Modern Dark Mode (Vercel/Linear style):**
```css
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.970 0 0);
  --muted: oklch(0.970 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --border: oklch(0.922 0 0);
  --radius: 0.625rem;
  --font-sans: Inter, system-ui, sans-serif;
}
```

**Neo-Brutalism (90s web revival):**
```css
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0 0 0);
  --primary: oklch(0.649 0.237 26.97);
  --secondary: oklch(0.968 0.211 109.77);
  --accent: oklch(0.564 0.241 260.82);
  --border: oklch(0 0 0);
  --radius: 0px;
  --shadow: 4px 4px 0px 0px hsl(0 0% 0%);
  --font-sans: DM Sans, sans-serif;
  --font-mono: Space Mono, monospace;
}
```

**Glassmorphism:**
```css
.glass {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 1rem;
}
```

### 4. Animation Guidelines

**Micro-syntax for planning:**
```
button: 150ms [S1→0.95→1] press
hover: 200ms [Y0→-2, shadow↗]
fadeIn: 400ms ease-out [Y+20→0, α0→1]
slideIn: 350ms ease-out [X-100→0, α0→1]
bounce: 600ms [S0.95→1.05→1]
```

**Common patterns:**
- Entry animations: 300-500ms, ease-out
- Hover states: 150-200ms
- Button press: 100-150ms
- Page transitions: 300-400ms

### 5. Implementation Rules

**Tailwind CSS:**
```html
<!-- Import via CDN for prototypes -->
<script src="https://cdn.tailwindcss.com"></script>
```

**Flowbite (component library):**
```html
<link href="https://cdn.jsdelivr.net/npm/flowbite@2.0.0/dist/flowbite.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/flowbite@2.0.0/dist/flowbite.min.js"></script>
```

**Icons (Lucide):**
```html
<script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>
<script>lucide.createIcons();</script>
```

**Images:**
- Use real placeholder services: Unsplash, placehold.co
- Never make up image URLs
- Example: `https://images.unsplash.com/photo-xxx?w=800&h=600`

### 6. Responsive Design

Always design mobile-first and responsive:

```css
/* Mobile first */
.container { padding: 1rem; }

/* Tablet */
@media (min-width: 768px) {
  .container { padding: 2rem; }
}

/* Desktop */
@media (min-width: 1024px) {
  .container { max-width: 1200px; margin: 0 auto; }
}
```

### 7. Accessibility

- Use semantic HTML (header, main, nav, section, article)
- Include proper heading hierarchy (h1 → h2 → h3)
- Add aria-labels to interactive elements
- Ensure sufficient color contrast (4.5:1 minimum)
- Support keyboard navigation

### 8. Component Design Tips

**Cards:**
- Subtle shadows, not heavy drop shadows
- Consistent padding (p-4 to p-6)
- Hover state: slight lift + shadow increase

**Buttons:**
- Clear visual hierarchy (primary, secondary, ghost)
- Adequate touch targets (min 44x44px)
- Loading and disabled states

**Forms:**
- Clear labels above inputs
- Visible focus states
- Inline validation feedback
- Adequate spacing between fields

**Navigation:**
- Sticky header for long pages
- Clear active state indication
- Mobile-friendly hamburger menu

---

## Quick Reference

| Element | Recommendation |
|---------|---------------|
| Primary font | Inter, Outfit, DM Sans |
| Code font | JetBrains Mono, Fira Code |
| Border radius | 0.5rem - 1rem (modern), 0 (brutalist) |
| Shadow | Subtle, 1-2 layers max |
| Spacing | 4px base unit (0.25rem) |
| Animation | 150-400ms, ease-out |
| Colors | oklch() for modern, avoid generic blue |

---

*Based on SuperDesign patterns — https://superdesign.dev*

```

##### 核心工作流 (Design Workflow)

目的 ：防止 AI 一上来就写代码，导致结构混乱。 规则 ：强制 AI 必须分 4 步走：

1.  Layout Design（布局） ：先画草图。
    
2.  Theme Design（主题） ：定颜色、字体。
    
3.  Animation Design（动效） ：规划交互动画。
    
4.  Implementation（实现） ：最后才是写代码。
    

作用 ：这就像强迫建筑师在盖楼前必须先画蓝图，确保逻辑清晰。

##### 布局设计 (Layout Design)

内容 ：要求 AI 使用 ASCII 字符画出界面的线框图。 代码示例 ：

```plaintext
┌─────────────────────────────────────┐
│         HEADER / NAV BAR            │
├─────────────────────────────────────┤
│                                     │
│            HERO SECTION             │
│         (Title + CTA)               │
│                                     │
├─────────────────────────────────────┤
│   FEATURE   │  FEATURE  │  FEATURE  │
│     CARD    │   CARD    │   CARD    │
├─────────────────────────────────────┤
│            FOOTER                   │
└─────────────────────────────────────┘

```

作用 ：让用户在写代码前就能直观地看到页面结构，方便调整。

##### 主题指南 (Theme Guidelines)

目的 ：确立“高颜值”的基调，杜绝丑陋的默认样式。 关键规则 ：

*   颜色 ：严禁使用默认的 Bootstrap 蓝 ( #007bff )，那是 10 年前的审美。强制使用 oklch() 这种现代色彩空间，颜色更鲜艳、层次更丰富。
    
*   字体 ：列出了一份“不仅能用，而且好看”的 Google Fonts 白名单（如 Inter, JetBrains Mono），防止 AI 瞎选字体。
    
*   间距 ：强制使用 0.25rem (4px) 为倍数的间距系统，保证页面整齐划一。
    

如在项目中引入了 Inter (无衬线) 和 Noto Serif SC (衬线)。在 index.html 引入：

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Serif+SC:wght@400;600;700&display=swap" 
```

应用：

```html
body { font-family: 'Inter', 'Noto Serif SC', system-ui, sans-serif; ... }
```

再如使用oklch()定义颜色：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/c279c6d2-0a12-4378-85e0-1d22c597ec86.png)

##### 主题模式 (Theme Patterns)

内容 ：预设了三套当下最火的设计风格代码，AI 可以直接“抄作业”。

1.  Modern Dark Mode ：模仿 Vercel/Linear 的暗黑风格，极简、高端。
    
2.  Neo-Brutalism ：新野兽主义，高饱和度、粗边框、无圆角，非常个性。
    
3.  Glassmorphism ：毛玻璃风格，背景模糊、半透明，适合现代感强的界面。 
    

作用 ：让 AI 生成的页面自带高级感，不再是千篇一律的白底黑字。

如在index.html定义CSS类采用了Glassmorphism毛玻璃风格：

```html
.glass { background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(12px); border: 1px solid rgba(255, 255, 255, 0.5); }
```

应用：

```html
<nav class="fixed top-0 left-0 right-0 z-50 glass">
```

##### 动画指南 (Animation Guidelines)

目的 ：让页面“活”起来，不再是死板的 PPT。 创新点 ：发明了一套微语法（Micro-syntax）来描述动画。

*   例如： button: 150ms \[S1→0.95→1\] press
    
*   意思是：按钮按下时，150毫秒内，大小从 100% 缩放到 95% 再弹回 100%。 
    

作用 ：指导 AI 即使在写静态页面时，也要把 CSS 动画（transition/keyframe）写进去。

如在index.html中的 CSS 中定义了 fadeInUp 关键帧，完全对应指南中的 Y+20→0 (位移) 和 α0→1 (透明度)。虽然时长设置为 0.6s (600ms)，比指南的 400ms 稍慢，但逻辑一致，营造了更优雅的氛围。

```html
.fade-in-up { animation: fadeInUp 0.6s ease-out forwards; }
@keyframes fadeInUp { 
    from { opacity: 0; transform: translateY(20px); } /* Y+20, α0 */
    to { opacity: 1; transform: translateY(0); }      /* Y0, α1 */
}
```

文章卡片 .article-item 设置了 transition: all 0.2s ease ，精确匹配指南的 200ms 。

```html
.article-item { transition: all 0.2s ease; } /* 200ms */
.article-item:hover { background: var(--secondary); }
```

##### 实现规则 (Implementation Rules)

目的 ：技术栈约束，确保代码质量和可运行性。 强制要求 ：

*   CSS ：必须用 Tailwind CSS （现代前端标配）。
    
*   组件 ：推荐用 Flowbite （基于 Tailwind 的组件库）。
    
*   图标 ：必须用 Lucide （轻量、美观的 SVG 图标库）。
    
*   图片 ： 必须使用真实图床 （Unsplash/placehold.co），严禁 AI 瞎编链接导致裂图。 
    

如在article-1.html 中，文章封面图使用了 Unsplash 图片：

```html
<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?w=1200&h=600&fit=crop" alt="Cover" ...>
```

在index.html 引入库：

```html
<script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>
```

在 index.html 使用图标（例如笔的图标）：

```html
<i data-lucide="pen-line" class="w-5 h-5 text-white"></i>
```

在 index.html 初始化：

```html
<script>lucide.createIcons();</script>
```

作用 ：保证代码复制出去就能跑，且依赖库都是业内主流选择。

##### 响应式设计 (Responsive Design)

目的 ：确保页面在手机、平板、电脑上都能看。 

规则 ： Mobile-first （优先设计手机版），然后用 @media 查询适配大屏。 

作用 ：防止 AI 只生成一个宽屏网页，导致在手机上排版错乱。

##### 可访问性 (Accessibility)

目的 ：让页面符合国际无障碍标准（a11y）。 规则 ：

*   用语义化标签（<nav> , <main>）而不是满屏 <div>
    
*   颜色对比度要够高（看得清）。
    
*   按钮要有 aria-label （读屏器能读）。 
    

作用 ：提升代码的专业度，这通常是初级程序员容易忽略的地方。

##### 组件设计技巧 (Component Design Tips)

内容 ：针对具体组件的微观设计指导。

*   卡片 ：阴影要轻（Subtle shadows），不要黑乎乎的一坨。
    
*   按钮 ：点击区域要够大（适合手指点）。
    
*   表单 ：输入框要有清晰的 Focus 状态（高亮）。 
    

作用 ：这些规则保证了组件不仅好看，而且好用。

##### 快速参考 (Quick Reference)

内容 ：一张总结表。

作用 ：这是给 AI 的“备忘录”，汇总了字体、圆角、动画时长的推荐值，方便它在生成代码时快速查阅，保持前后一致。

### 文件：

附件：《superdesign.zip》（见原钉钉文档，未包含在本仓库）