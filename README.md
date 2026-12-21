# Yue Zhang 的学术主页

纯 HTML/CSS 静态网站，包含英文、日文、中文三种语言，不依赖任何框架。

```
homepage/
├── index.html            英文版（首页）
├── ja/index.html         日文版
├── zh/index.html         中文版
└── assets/
    ├── style.css         三个语言共用的样式
    ├── ZhangYue_CV.pdf   英文简历（从 ZhangYueCV_en.pdf 复制）
    └── photo.jpg         个人照片（需要自己放进来）
```

## 发布前要做的事

1. **放照片**：把证件照或正装照存成 `assets/photo.jpg`。建议竖版，宽高比约 5:6，宽度 600px 左右。没有照片时会显示 "YZ" 的占位块。
2. **检查内容**：特别是日文版里的专有名词，比如奖学金名称和 UWW 各职务的日文叫法。

## 用 GitHub Pages 发布（免费）

1. 注册或登录 GitHub，新建一个仓库，名字必须是 `你的用户名.github.io`，设为 Public。
2. 在仓库页面点 **Add file → Upload files**，把 `homepage` 文件夹**里面的**所有文件和文件夹拖进去（不要连 `homepage` 这一层一起拖），然后点 **Commit changes**。
3. 进入仓库的 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`、文件夹选 `/ (root)`，保存。
4. 等一两分钟，网站就会出现在 `https://你的用户名.github.io/`。日文版是 `/ja/`，中文版是 `/zh/`。

## 以后怎么更新

- 改文字：在 GitHub 网页上打开对应的 `index.html`，点铅笔图标直接编辑并提交。三种语言是三个文件，改一处内容记得三处都改。
- 更新简历：重新编译英文简历后，把 `ZhangYueCV_en.pdf` 复制成 `assets/ZhangYue_CV.pdf` 再上传覆盖。
- 记得同时更新页脚里的 "Last updated"。

## 网站上线后

- 把英文简历 `\homepage{...}`、套磁邮件署名和 Google Sites 旧主页里的链接都换成新网址。
- 旧的 Google Sites 可以保留个人生活内容，或者在首页放一个指向新主页的链接。
