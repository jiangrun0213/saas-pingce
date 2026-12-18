# China-Tools für Deutschland · 面向德国的中国工具推荐

为德语和中文读者提供 SaaS 工具目录、分类浏览和对比文章。首页展示精选中国工具，也可以按项目管理等类别查找同类产品。

首次访问默认使用德语。切换到中文后，浏览器会在本地保存语言偏好。

## 本地运行

准备好 Node.js 和 npm，在仓库根目录执行以下命令。

```sh
npm ci
npm run dev
```

打开 [本地首页](http://localhost:3000)，或使用终端显示的地址。

## 维护内容

| 要修改的内容 | 对应文件 |
| --- | --- |
| 中国工具条目 | [china-tools.ts](src/data/china-tools.ts) |
| 通用工具和目录汇总 | [tools.ts](src/data/tools.ts) |
| 分类与子分类 | [categories.ts](src/data/categories.ts) |
| 评测与对比文章 | [articles.ts](src/data/articles.ts) |
| 站点名称和描述 | [config.ts](src/lib/config.ts) |
| 界面译文 | [i18n.ts](src/lib/i18n.ts) |
| 首页展示和筛选逻辑 | [page.tsx](src/app/page.tsx) |

添加工具时，先在分类文件里确认对应的 `slug`，再参照同类条目填写 `categorySlug` 和中德文内容。保存后切换两种语言，检查分类、标题和详情链接。

## 检查与构建

项目使用 Next.js 16、React 19、TypeScript 和 Tailwind CSS 4。完整依赖见 [package.json](package.json)。

| 命令 | 用途 |
| --- | --- |
| `npm run lint` | 运行 ESLint |
| `npm run build` | 构建生产版本 |
| `npm start` | 构建成功后启动生产服务 |
