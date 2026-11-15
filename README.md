# 复材小站 · 多板块内容索引

复材小站（复合材料知识）的静态站点：把**公众号长文**、**B 站视频**、**AI 知识库**三个板块的入口与内容索引放在一处。

纯静态 HTML + 内联 CSS/JS，无构建步骤、无依赖，可直接托管在 GitHub Pages。

---

## 页面结构

| 文件 | 页面 | 内容 |
|---|---|---|
| `index.html` | 首页 | 三屏滑动：标题屏 → 三大板块 → 功能对比 |
| `wechat.html` | 公众号内容索引 | 10 个合集（5 类）· 209 篇 · 学习路线 · 热门文章 Top 10 |
| `bilibili.html` | B 站内容索引 | 26 个合集 + 8 个系列（6 类）· 244 支视频 · 学习路线 · 热门视频 Top 10 |
| `knowledge.html` | AI 知识库 | 9 类目录 · 2,634 条资料 · 5 个典型提问场景 · 三步加入流程 |
| `images/` | 资源 | 页面用到的封面、截图与备案徽标 |

所有链接均为**相对路径**（`./wechat.html`、`./images/xxx.jpg`），因此放在任何子路径下（如 `https://用户名.github.io/仓库名/`）都能正常工作。

---

## 本地预览

不需要装任何东西，直接双击 `index.html` 即可；也可用任意静态服务器：

```bash
# Python 3
python -m http.server 8899

# Node.js
npx serve .
```

然后访问 <http://localhost:8899>。

---

## 部署到 GitHub Pages

### 方式 A：网页上传（不用装 git）

1. GitHub 新建仓库，**Public**（Pages 免费版需要公开仓库），不要勾选自动生成 README
2. 进入仓库 → **Add file → Upload files**
3. 把本包**解压后**的所有文件拖进去（必须包含 `index.html` 与 `images/` 文件夹，且都在仓库根目录）
4. 提交（Commit changes）
5. 仓库 → **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main`、目录选 `/ (root)` → Save
6. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

### 方式 B：命令行

```bash
cd 解压后的目录
git init
git add .
git commit -m "deploy: 复材小站静态站"
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

推送后在 **Settings → Pages** 里按上面第 5 步开启即可。

> `.nojekyll` 文件已包含在包内，用来关闭 GitHub Pages 的 Jekyll 处理，避免文件名或目录被忽略。

---

## 绑定自己的域名（可选）

1. 仓库 → Settings → Pages → **Custom domain** 填入域名（如 `www.example.com`）→ Save
2. 到域名服务商添加 DNS 记录：
   - 子域名（如 `www`）：`CNAME` → `<用户名>.github.io`
   - 根域名（如 `example.com`）：`A` 记录指向 `185.199.108.153` / `185.199.109.153` / `185.199.110.153` / `185.199.111.153`
3. 回到 Pages 勾选 **Enforce HTTPS**（证书签发通常需要几分钟到十几分钟）
4. 仓库根目录会生成 `CNAME` 文件，**不要删**

⚠️ 注意：页脚已放备案号（`粤ICP备2026174197号-1`、`粤公网安备44010602017776号`）。若改用自定义域名或换主机，请确认备案信息与实际接入商一致；GitHub Pages 的服务器在境外，用已备案域名指向它属于"备案信息与接入商不一致"，需要格外留意合规要求。

---

## 更新内容

- 修改文案/数据：直接编辑对应 HTML 文件，重新上传覆盖即可（Pages 会自动重建）
- 替换图片：保持文件名不变放进 `images/`，无需改代码
- 公众号 / B 站合集有变动时，需要同步更新 `wechat.html`、`bilibili.html` 的分类、篇数与学习路线，以及首页 `index.html` 的功能对比数字

---

## 说明

- 页面中的合集封面、视频封面来自公众号与 B 站公开页面，仅用于内容导航
- AI 知识库的软件界面截图为公开渠道图片，仅作操作示意
- 备案徽标 `images/beian.png` 为公安备案官方图标
