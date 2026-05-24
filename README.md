# Alex 简历优化 & 求职陪跑 PPT — 部署与导出指南

## 文件说明

- `index.html` — 完整的 26 页风格探索版 HTML PPT，零依赖，单文件即可运行
- 所有样式/脚本内联，相对路径引用，可作为独立目录部署

---

## 一、本地预览

直接在浏览器中打开 `index.html` 即可，或者启动本地服务器：

```bash
# 方法 1: Python (推荐)
cd /Users/alex/WorkBuddy/2026-05-24-16-11-46/outputs/final/frontend-slides
python3 -m http.server 8080
# 访问 http://localhost:8080

# 方法 2: 直接打开文件
open index.html
```

---

## 二、部署到静态托管平台（推荐）

### 方案 A: Vercel（推荐 — 免费、零配置）

1. 访问 https://vercel.com/signup 注册账号（支持 GitHub/Google 登录）
2. 安装 Vercel CLI：
   ```bash
   npm i -g vercel
   ```
3. 登录：
   ```bash
   vercel login
   ```
4. 部署：
   ```bash
   cd /Users/alex/WorkBuddy/2026-05-24-16-11-46/outputs/final/frontend-slides
   vercel --prod
   ```
5. 按提示操作，部署完成后会得到一个 `https://xxx.vercel.app` 的链接

### 方案 B: Netlify（Drop 部署）

1. 访问 https://app.netlify.com/drop
2. 将 `outputs/final/frontend-slides/` 整个文件夹拖入页面
3. 自动部署，获得分享链接

### 方案 C: GitHub Pages

1. 将 `frontend-slides/` 文件夹推送到 GitHub 仓库
2. 在仓库 Settings → Pages → Source 选择 `main` 分支
3. 访问 `https://你的用户名.github.io/仓库名/` 

### 方案 D: 腾讯云 COS / 阿里云 OSS（国内推荐）

1. 创建存储桶，开启静态网站托管
2. 上传 `index.html` 到存储桶
3. 绑定自定义域名（可选）
4. 通过 CDN 加速访问，国内访问速度更快

---

## 三、PDF 导出方案

### 方案 A: 浏览器打印（最简单）

1. 在浏览器中打开 `index.html`
2. Cmd+P (Mac) / Ctrl+P (Windows) 打开打印
3. 设置：
   - 布局：纵向
   - 边距：无
   - 勾选「背景图形」
4. 另存为 PDF

### 方案 B: Playwright 自动化导出（高质量）

```bash
# 安装 Playwright
npm install playwright
npx playwright install chromium

# 在同目录创建 export-pdf.js:
```

创建 `export-pdf.js` 文件：

```javascript
const { chromium } = require('playwright');
const path = require('path');

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  await page.setViewportSize({ width: 1920, height: 1080 });
  await page.goto(`file://${path.resolve(__dirname, 'index.html')}`);

  // 等待所有动画完成
  await page.waitForTimeout(3000);

  // 获取所有 slide
  const slides = await page.$$('.slide');
  const pdfBuffers = [];

  for (let i = 0; i < slides.length; i++) {
    const slide = slides[i];
    await slide.scrollIntoViewIfNeeded();
    await page.waitForTimeout(500);

    const buffer = await slide.screenshot({ type: 'png', fullPage: false });
    pdfBuffers.push(buffer);
  }

  // 使用 pdf-lib 合并为 PDF
  const { PDFDocument } = require('pdf-lib');
  const pdfDoc = await PDFDocument.create();

  for (const buffer of pdfBuffers) {
    const img = await pdfDoc.embedPng(buffer);
    const page = pdfDoc.addPage([1920, 1080]);
    page.drawImage(img, { x: 0, y: 0, width: 1920, height: 1080 });
  }

  const pdfBytes = await pdfDoc.save();
  require('fs').writeFileSync('Alex-简历优化求职陪跑.pdf', pdfBytes);

  await browser.close();
  console.log('PDF exported successfully!');
})();
```

运行：
```bash
npm install pdf-lib
node export-pdf.js
```

### 方案 C: 使用本技能脚本（如果有）

项目自带导出脚本，运行：
```bash
bash /Users/alex/.workbuddy/plugins/marketplaces/experts/plugins/humanize-ppt-team/skills/frontend-slides/scripts/export-pdf.sh index.html
```

---

## 四、操作说明

| 操作 | 方式 |
|------|------|
| 上一页 | ↑ / ← / 向上滚动 |
| 下一页 | ↓ / → / 空格键 / 向下滚动 |
| 跳转首页 | Home 键 |
| 跳转末页 | End 键 |
| 移动端 | 上下滑动屏幕 |
| 快速跳转 | 点击右侧圆点导航 |

---

## 五、自定义修改

### 更换配色

在 `index.html` 中找到 `:root` CSS 变量块，修改以下变量：

```css
:root {
  --coral: #FF6B35;        /* 主品牌色 */
  --coral-light: #FF8C5A;  /* 浅品牌色 */
  --bg-deep: #13151A;      /* 最深背景 */
  --bg-primary: #1A1D25;   /* 主背景 */
  --mint: #00B894;         /* 成功/正向色 */
  --yellow: #FDCB6E;       /* 高亮/警示色 */
}
```

### 替换占位素材

搜索 `<!-- Placeholder` 注释找到所有占位标记：
- Slide 6: Alex 个人照片 (`.story-avatar`)
- Slide 26: 微信二维码 (`.contact-qr-placeholder`)
- 替换为真实图片后删除占位标记

### 调整内容

所有文字直接嵌入在 HTML 中，搜索对应中文即可定位修改。

---

## 六、风格选择理由

### 设计关键词
**现代、年轻、有质感、非学术风**

### 核心设计决策

| 维度 | 选择 | 理由 |
|------|------|------|
| 配色体系 | 暖珊瑚橙 + 深炭灰 + 薄荷绿 | 温暖不失专业，面向大学生有亲和力 |
| 背景风格 | 深色主题 + 渐变光晕 | 高级感、适合社交媒体截图传播 |
| 排版风格 | 大标题 + 大留白 + 大字报 | 手机端可读性强，适合截图传播 |
| 动画节奏 | 平滑淡入 + 数字滚动 | 高级但不花哨，关键页面有冲击力 |
| 卡片形态 | 磨砂玻璃态 + 圆角 | 现代设计语言，增加层次感 |
| 字体选择 | Syne (标题) + DM Sans (正文) | Syne粗壮有力有识别度，DM Sans亲和易读 |

### 与竞品差异化
- 不用紫色渐变/白色背景等常见AI美学
- 深色主题在求职类内容中更具辨识度
- 大字报设计适合小红书/公众号多图排版
