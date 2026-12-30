# 信号2 · 跨时空对讲机（网页版）

以韩剧《信号2》里那台跨越时空的对讲机为原型做的网页互动装置。纯静态、零依赖、单文件 `index.html`，已部署在 **GitHub Pages**。

> 在线地址（GitHub Pages）：<https://chenzhenxu.github.io/signal2-walkie/>  
> 备用镜像（WorkBuddy 托管）：<https://signal2-walkie.app.workbuddy.host/?sharecode=XVET6XKQLR>  
> 仓库地址：<https://github.com/chenzhenxu/signal2-walkie>

> 拧动旋钮，在 1989 / 1995 / 2016 三个频率之间切换；按住 PTT，听见从过去打来的电话；每一次回话，都会改写桌上那份案卷。

---

## 功能特性

- **复古警用对讲机外观**：纯 CSS 绘制的机身（天线、PWR 电源键、LED 指示灯、橙色荧光屏、扬声器格栅、可旋转旋钮、PTT 按键），桌面端三栏布局，手机端自动堆叠。
- **实时合成的电台音效**（Web Audio API，无任何音频文件）：电流底噪、按键咔哒、来电铃声、发射结束的 roger beep、时间线改写时的故障音。
- **三幕跨时空剧情**：1989 → 1995 → 2016，两轮选择、跨时空回话，每次改写都会让右侧「案卷」抖动并盖上红色「已改写」印章。
- **可选麦克风变声**：打开麦克风后按住 PTT 说话，声音会被带通滤波 + 失真处理成电台音色（建议戴耳机，避免啸叫）。
- **可选系统语音播报**：来电内容用浏览器的中文 TTS 读出，可随时关闭，只保留字幕和电流声。
- **可重复体验**：点「重置时间线」即可从头再来；通关后可以在输入框给任意频率留言，或按住 PTT 试音，1989 / 1995 会有人回你。

## 玩法速览

| 步骤 | 操作 |
| --- | --- |
| 开机 | 点击机身左上角 `PWR`（或点击屏幕） |
| 换台 | 点击旋钮，或点机身下方的频道卡（CH 01 · 1989 / CH 02 · 1995 / CH 03 · 2016） |
| 接听 / 发射 | 按住 `PTT` 或空格键；鼠标、触屏、键盘均可 |
| 回话 | 点选高亮的选项，或按住 PTT 直接说出高亮的那一句 |
| 通关后 | 下方输入框发文字，或按住 PTT 试音（开启麦克风时会真实发射你的声音） |

流程提示条会一直告诉你下一步该做什么，跟着屏幕提示走即可。

## 目录结构

```
.
├── index.html     # 全部内容：结构 + 样式 + 脚本（单文件，无外部资源）
├── README.md      # 本说明
├── .gitignore
└── .nojekyll      # 告诉 GitHub Pages 不要用 Jekyll 处理（空文件）
```

## 本地预览

直接双击 `index.html` 就能玩（音效、剧情、TTS 都可用；麦克风在 `file://` 下可能被浏览器禁用）。

想完整体验麦克风，用本地静态服务器打开：

```bash
# 在项目目录执行（任选其一）
python -m http.server 8080
# 或
npx serve .
```

然后访问 `http://localhost:8080`。`localhost` 属于安全上下文，可以正常申请麦克风权限。

## 部署方式（GitHub Pages）

GitHub Pages 自带 HTTPS，所以麦克风在线上也能用。

**当前仓库已经配好，不需要再做任何设置**：

- 仓库：`chenzhenxu/signal2-walkie`（Public）
- Pages 来源：`main` 分支 `/ (root)` 直接发布（Deploy from a branch）
- 访问地址：<https://chenzhenxu.github.io/signal2-walkie/>
- 每次 `git push` 到 `main` 后自动重新构建，通常 1～2 分钟生效

### 从零复现（换一个仓库 / 换一个账号）

```bash
cd 项目目录
git init -b main
git add .
git commit -m "feat: signal2 cross-time walkie-talkie"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后在仓库页面操作：

1. **Settings** → 左侧 **Pages**。
2. **Build and deployment** → **Source** 选 **Deploy from a branch**。
3. Branch 选 `main`，目录选 `/ (root)`，点 **Save**。
4. 等 1～3 分钟，页面顶部会出现访问地址。

> 免费账号需要将仓库设为 **Public** 才能开启 Pages；私有仓库需要付费计划。

### 访问地址规则

| 仓库名形式 | 访问地址 |
| --- | --- |
| 普通仓库 `signal2-walkie` | `https://<你的用户名>.github.io/signal2-walkie/` |
| 用户站点仓库 `<你的用户名>.github.io` | `https://<你的用户名>.github.io/` |

本项目是单文件 `index.html` 且全部使用相对资源，放在 `/仓库名/` 子路径下也能正常运行，不需要改任何配置。

### 更新内容

```bash
git add .
git commit -m "update: 调整文案"
git push
```

推送后 1～2 分钟自动生效。浏览器有缓存，强制刷新（`Ctrl+F5`）即可看到最新版。

### 可选：改用 GitHub Actions 自动部署

如果以后想用 CI 发布（例如加构建步骤、检查），可以改用 Actions：

1. 在仓库新建 `.github/workflows/pages.yml`：

   ```yaml
   name: Deploy to GitHub Pages

   on:
     push:
       branches: [main]
     workflow_dispatch:

   permissions:
     contents: read
     pages: write
     id-token: write

   concurrency:
     group: pages
     cancel-in-progress: true

   jobs:
     deploy:
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/configure-pages@v5
         - uses: actions/upload-pages-artifact@v3
           with:
             path: '.'
         - uses: actions/deploy-pages@v4
           id: deployment
   ```

2. **Settings → Pages → Source** 改为 **GitHub Actions**。
3. 推送一次（或到 Actions 页手动 Run workflow），等 `deploy` 任务变绿即可。

两种方式二选一，不要同时启用。

### 自定义域名（可选）

1. 仓库 **Settings → Pages → Custom domain** 填入你的域名并保存。
2. 在域名服务商处添加一条 CNAME 记录指向 `<你的用户名>.github.io`。
3. 等 DNS 生效后勾选 **Enforce HTTPS**。

## 常见问题

**打开后没有声音？**
先点一下 `PWR` 开机。浏览器禁止页面自动出声，所有音效都在你第一次点击后才会启动；顶栏「音效 · 开/关」可随时静音。

**没有系统播报语音？**
「播报」用的是浏览器自带的 `speechSynthesis` 中文语音。系统里没装中文语音包时会自动跳过播报，只显示字幕和电流声，不影响流程；点「播报」可关闭该功能，字幕会更快出现。

**麦克风打不开？**
- 必须通过 `https://` 或 `http://localhost` 访问，`file://` 直接打开或 `http://192.168.x.x` 局域网地址会被浏览器禁用麦克风。
- 首次点击「麦克风 · 关」时浏览器会弹出权限请求，需要点允许。
- 打不开也不影响游戏，自动使用文字 / 选项模式。

**开启麦克风后啸叫？**
把声音处理成电台音色后会从扬声器播放出来，再被麦克风拾取形成回授。**戴耳机**即可，或者不开启麦克风。

**访问 404？**
- 确认仓库里 `index.html` 在根目录，且文件名大小写正确。
- 刚保存 Pages 设置需要等 1～3 分钟。
- 地址末尾要带仓库名（用户站点仓库除外），例如 `https://chenzhenxu.github.io/signal2-walkie/`。

**手机上行不行？**
可以，页面已做移动端适配（390px 宽度下无横向滚动），触屏按住 PTT 即可发射，建议竖屏使用。

## 技术说明

- 单文件、无框架、无构建；除一行异步的页面访问统计脚本外没有任何外部请求（字体使用系统字体，图标为内联 SVG），断网也能正常运行。
- 音效全部由 Web Audio 实时合成：白噪声 + 棕噪声经带通滤波做底噪，振荡器做提示音。
- 时间线状态只保存在内存中，刷新页面即回到起点；不收集任何数据，没有后端。

## 版权声明

同人向粉丝作品，仅供娱乐与学习，与官方无关。韩剧《信号2》及其中角色、设定版权归 tvN / HBO Max 等原权利方所有。
