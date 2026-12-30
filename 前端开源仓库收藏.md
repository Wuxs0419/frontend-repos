# 前端开源仓库收藏

> 来源：APP喵《12 个顶级前端开源仓库：组件库、UI 动效、动画与数据可视化》
> 整理日期：2026-12-30
> 用途：开新项目时按分类直接取用，复制安装命令即可。

## 快速索引

| # | 项目 | 分类 | 生态 | 许可证 |
|---|------|------|------|--------|
| 1 | [shadcn/ui](https://github.com/shadcn-ui/ui) | 组件库 | React + Tailwind | MIT |
| 2 | [Apache ECharts](https://github.com/apache/echarts) | 数据可视化 | 框架无关 | Apache-2.0 |
| 3 | [Magic UI](https://github.com/magicuidesign/magicui) | UI 动效 | React + Tailwind + Motion | MIT |
| 4 | [Ant Design](https://github.com/ant-design/ant-design) | 企业级组件库 | React | MIT |
| 5 | [Motion](https://github.com/motiondivision/motion) | 动画引擎 | React | MIT |
| 6 | [Lucide](https://github.com/lucide-icons/lucide) | 图标库 | 框架无关 | ISC |
| 7 | [cmdk](https://github.com/dip/cmdk) | 命令面板 | React | MIT |
| 8 | [Radix Primitives](https://github.com/radix-ui/primitives) | 无头交互原语 | React | MIT |
| 9 | [Mantine](https://github.com/mantinedev/mantine) | 全功能组件库 | React | MIT |
| 10 | [Anime.js](https://github.com/juliangarnier/anime) | 创意动画引擎 | 框架无关 | MIT |
| 11 | [React Dropzone](https://github.com/react-dropzone/react-dropzone) | 文件拖拽上传 | React | MIT |
| 12 | [React Toggle Dark Mode](https://github.com/hooray/react-toggle-dark-mode) | 深色模式开关 | React | MIT |

---

## 一、组件库与 UI 库

### 1. shadcn/ui
- **地址**：https://github.com/shadcn-ui/ui
- **定位**：不是 npm 包，而是可直接复制进项目的组件源码，基于 Radix + Tailwind。代码在自己仓库里，想怎么改怎么改，不用跟组件库 API 较劲。
- **安装**：
  ```bash
  npx shadcn@latest init
  # 按需添加组件，例如
  npx shadcn@latest add button card dialog
  ```
- **适用**：新项目打底、需要完全掌控样式的项目。
- **注意**：组件源码复制进项目后随项目走，升级需手动同步。

### 2. Ant Design
- **地址**：https://github.com/ant-design/ant-design
- **定位**：国内最主流的企业级 React 组件库，表格、表单、树、日期选择器等后台刚需组件一应俱全，设计规范成熟。
- **安装**：
  ```bash
  npm install antd
  # 按需引入（推荐）
  npm install babel-plugin-import
  ```
- **适用**：中后台管理系统、企业级应用。

### 3. Mantine
- **地址**：https://github.com/mantinedev/mantine
- **定位**：120+ 组件、70+ Hooks 的全功能 React UI 库，日期选择、富文本、通知、抽屉都内置，主题定制灵活。
- **安装**：
  ```bash
  npm install @mantine/core @mantine/hooks
  ```
- **适用**：后台系统、工具型产品，开箱即用。

### 4. Radix Primitives
- **地址**：https://github.com/radix-ui/primitives
- **定位**：无样式、可访问性拉满的底层交互原语。弹窗、菜单、提示框的焦点管理、键盘导航、ARIA 属性全处理好，只需套自己的样式。
- **安装**：
  ```bash
  npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu
  # 按需要的原语逐个安装
  ```
- **适用**：自己写组件库 / 做设计系统时的底层基座（shadcn/ui 就建立在它之上）。

---

## 二、动效与动画

### 5. Magic UI
- **地址**：https://github.com/magicuidesign/magicui
- **定位**：为设计工程师准备的动效组件库，复制粘贴即可装高级感动画：文字特效、粒子背景、Bento 网格、跑马灯。
- **安装**：
  ```bash
  npx shadcn@latest init   # 与 shadcn/ui 体系一致
  npx shadcn@latest add magicui
  ```
- **适用**：落地页、宣传页、需要"高级感"的营销界面。

### 6. Motion（原 Framer Motion）
- **地址**：https://github.com/motiondivision/motion
- **定位**：React 生态最主流的动画库。手势、布局动画、滚动触发、页面转场齐全，声明式写法：给组件加 `animate` 属性就动。
- **安装**：
  ```bash
  npm install motion        # 新包名，兼容 framer-motion 用法
  # 或
  npm install framer-motion
  ```
- **适用**：需要复杂交互动画的 React 应用。

### 7. Anime.js
- **地址**：https://github.com/juliangarnier/anime
- **定位**：轻量但强大的 JS 动画引擎。CSS 属性、SVG 路径、DOM 元素、JS 对象都能动，时间轴编排灵活。
- **安装**：
  ```bash
  npm install animejs
  ```
- **适用**：创意型页面、品牌官网的细腻入场与交互动画；非 React 项目首选。

---

## 三、数据可视化

### 8. Apache ECharts
- **地址**：https://github.com/apache/echarts
- **定位**：国产开源图表天花板。折线、柱状、地图、关系图、3D 全覆盖，配置项驱动，中文文档友好，后台系统和数据大屏标配。
- **安装**：
  ```bash
  npm install echarts
  # Vue
  npm install echarts vue-echarts
  ```
- **适用**：数据大屏、报表、地图可视化。框架无关，Vue / React / 原生都能接。

---

## 四、交互细节与图标

### 9. Lucide
- **地址**：https://github.com/lucide-icons/lucide
- **定位**：Feather 图标继任者，1500+ 风格统一的开源图标，线条干净、粗细一致。React / Vue / Svelte / 原生 JS 都有官方包。
- **安装**：
  ```bash
  npm install lucide-react     # React
  npm install lucide-vue-next  # Vue 3
  ```
- **适用**：几乎所有前端项目的默认图标选择。

### 10. cmdk
- **地址**：https://github.com/dip/cmdk
- **定位**：⌘K 全局命令面板组件，Linear / Vercel 那种按快捷键弹出搜索框、输入即跳转的体验。过滤、键盘导航、分组内置。
- **安装**：
  ```bash
  npm install cmdk
  ```
- **适用**：给应用加全局搜索 / 快捷操作入口。

### 11. React Dropzone
- **地址**：https://github.com/react-dropzone/react-dropzone
- **定位**：React 文件拖拽上传事实标准。拖拽区域、文件类型与大小校验、拖入状态管理全封装好，只需处理拿到文件后的上传逻辑。
- **安装**：
  ```bash
  npm install react-dropzone
  ```
- **适用**：文件上传场景。

### 12. React Toggle Dark Mode
- **地址**：https://github.com/hooray/react-toggle-dark-mode
- **定位**：带太阳月亮 morph 动画的深色模式开关。图标形状平滑变形、星星淡入淡出，切换主题不再是生硬一闪。
- **安装**：
  ```bash
  npm install react-toggle-dark-mode
  ```
- **适用**：需要精致深色模式切换开关的项目。

---

## 按需调用速查

### 做后台系统
```bash
npm install antd                       # 或 @mantine/core
npm install echarts                     # 图表
npm install lucide-react                # 图标
```

### 做落地页 / 营销页
```bash
npx shadcn@latest init                  # 组件基座
npx shadcn@latest add magicui           # 动效组件
npm install motion                      # 复杂动画
npm install lucide-react                # 图标
```

### 做设计系统 / 自研组件
```bash
npm install @radix-ui/react-dialog @radix-ui/react-popover @radix-ui/react-select
npm install tailwindcss                 # 样式方案
npm install lucide-react                # 图标
```

### 纯原生 / 非 React 项目
```bash
npm install echarts      # 图表
npm install animejs      # 动画
npm install lucide-vue-next  # 若用 Vue
```

## 选型备忘
- **后台系统**：Ant Design / Mantine / shadcn/ui + ECharts
- **落地页**：Magic UI + Motion
- **图标**：直接 Lucide
- **许可**：以上均为 MIT / Apache-2.0 / ISC 宽松许可，商用前顺手确认各仓库 LICENSE 文件
