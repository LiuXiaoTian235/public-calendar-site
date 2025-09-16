# 公开个人日历网站（模板）

这是一个**最简单、可直接部署**的公开个人日历页面模板（静态网页）。默认使用 Google Calendar 的 iframe 嵌入方式。你也可以把它部署到 GitHub Pages、Netlify、Vercel 或任意静态网站空间。

---

## 一、准备你的 Google Calendar（谷歌日历）

1. 打开 [Google Calendar](https://calendar.google.com/)。  
2. 在左侧“我的日历”找到你想公开的日历，点击右侧`⋮` → **设置和共享**。  
3. 在“访问权限”中勾选 **对公众可用**（Make available to public）。  
   - 可选：只公开“忙/闲”信息（不显示具体事件标题与详情），以保护隐私。
4. 继续下滑到 **“日历整合（Integrate calendar）”** 一节，找到：  
   - **Calendar ID（日历 ID）**（通常形如 `xxx@group.calendar.google.com` 或 `yourname@gmail.com`）  
   - **Public URL to this calendar（公开链接）** 与 **Embed code（嵌入代码）**（我们将使用 iframe 方式）

> ⚠️ 提醒：把日历设置为“公众可见”意味着**任何知道网址的人都能看到**你公开的内容。请谨慎评估隐私。

---

## 二、修改本模板中的 iframe 参数

编辑 `index.html`：

- 把 `YOUR_CALENDAR_ID` 替换为你的 **Calendar ID**
- 把 `YOUR_TIMEZONE` 替换为你的时区（例如：`America/New_York`、`Asia/Shanghai` 等）

```html
<iframe
  src="https://calendar.google.com/calendar/embed?height=700&wkst=1&bgcolor=%23ffffff&ctz=YOUR_TIMEZONE&src=YOUR_CALENDAR_ID&color=%233F51B5&showTitle=0&showCalendars=0&showTabs=1&showPrint=0&showDate=1&showNav=1"
  width="100%"
  height="700"
  frameborder="0"
  scrolling="no">
</iframe>
```

保存后在浏览器打开 `index.html` 就能看到日历。

---

## 三、部署上线（以 GitHub Pages 为例）

1. 创建一个新的 GitHub 仓库（例如 `public-calendar-site`）。  
2. 把本文件夹所有内容上传/推送到仓库的 `main` 分支根目录。  
3. 打开仓库 → **Settings** → **Pages** → `Build and deployment` 选择：  
   - **Source**: Deploy from a branch  
   - **Branch**: `main` / `/ (root)`  
4. 几十秒后，Pages 会生成一个网址（形如 `https://你的用户名.github.io/public-calendar-site/`）。

> 其他静态托管（Netlify / Vercel / Cloudflare Pages 等）也很方便，基本都是“新建项目 → 选择仓库 → 一键部署”。

---

## 四、可选进阶：多日历与颜色

你可以在 iframe 的 `src` 上添加多个 `src=` 参数来同时显示多个日历，并为每个日历指定 `color=`：

```
...&src=CAL_ID_1&color=%233F51B5&src=CAL_ID_2&color=%23F4511E
```

> 颜色使用 URL 编码的十六进制（`#3F51B5` → `%233F51B5`）。

---

## 五、隐私与最佳实践

- 如果只想公开可约时间段，考虑只公开“忙/闲（free/busy）”信息，而非事件详情。  
- 给个人事件加上“私密”属性或放在不公开的日历中。  
- 如需在中国大陆稳定访问，建议准备镜像或静态截图（需要时）。  
- 你可以在 `README.html`（本文件的 HTML 版）里补充自己的联系信息、订阅说明等。

---

## 六、（可选）不用 Google 的方案

- **iCalendar (.ics) 静态源 + 前端渲染**：将 `.ics` 文件放在公开地址，前端用 JS 解析并渲染（如 FullCalendar + 解析库）。
- **自建 CalDAV/Nextcloud**：维护成本更高，但可完全自控，也能生成公共只读链接。  
- **专用服务**：如 Cal.com 主要面向预约场景；若仅展示日历，本模板更轻量。

---

模板发布时间：2025-09-16
