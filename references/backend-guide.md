# 公众号后台实操指南

面向 `mp.weixin.qq.com` 后台，记录登录、新建内容、填稿、传封面、核对广告位的可复用要点。浏览器操作统一用 `browser_use`（`plane="bu"`，`import aha_browser_use as bu`）。

## 1. 登录

- 打开 `https://mp.weixin.qq.com/`，页面出现二维码即判定为认证阻塞。
- 立即调用 `interaction.request_action`（`type="browserControl"`），请用户扫码并在手机确认；控制权交回后重新 `bu.snapshot()` 验证已进入后台首页（URL 含 `/cgi-bin/home`）。
- 不要读取或代填账号密码、验证码。

## 2. 新建内容

- 左侧「草稿箱」→「新的创作」→ 在弹出菜单选类型：文章 / 贴图 / 视频 / 播客等。用户说"贴图号/贴图"时选「贴图」。
- 跳转编辑器后 URL 通常含 `appmsg_edit_v2` 或 `appmsg_edit`，并带 `appmsgid`（草稿已保存的标识）。

## 3. 编辑器结构（贴图/图文）

- 标题和描述多为 `contenteditable` 的 `ProseMirror` div，不一定能被 snapshot 识别成可交互 ref；先用 JS 列出可见的 `[contenteditable]` 和 `input/textarea`，按位置（`getBoundingClientRect().top`）区分标题框（靠上、矮）与描述框（靠下、高）。
- 注意：DOM 里可能同时存在隐藏的普通文章编辑器元素（如 `textarea.js_title`），不要把它当当前贴图表单的标题框；以可见、有占位文字的那个为准。
- 给目标元素打标记：`el.id='wp_title'` / `el.id='wp_desc'`，便于后续定位。

## 4. 填写文字

- `bu.type` 只接受 Native ref（`n15` 这类），不接受 CSS/`#id`；拿不到 ref 时用 JS 操作。
- 中文 `bu.type` 偶发 `Unicode composition was not accepted` / `kTypeUnsupportedCharacters`。改用：
  - 聚焦后 `document.execCommand('insertText', false, 文本)` 走原生输入管线；
  - 或直接 JS 赋值后派发 `input`、`change` 事件触发框架同步。
- 描述框分段：该类 contenteditable 会规范化掉块级 `<p>`，只保留 `<br>`。用 `innerHTML` 拼 `<br>` 分条，条目之间用 `<br><br>` 空一行，再 `dispatchEvent(new Event('input',{bubbles:true}))` 和 `change`。
- 填完截图核对：标题计数（如 `13/20`）、条目是否逐条换行、标签是否在末尾。

## 5. 上传封面/配图

- 上传 `<input type=file>` 通常是隐藏的；先点击虚线上传区唤出菜单（本地上传 / 从图片库选择 / 扫码上传 / AI 配图），再用 `bu.upload_file(selector, 本地绝对路径)` 注入。
- 若有多个隐藏 file input，先用 JS 按 `accept` 和可见性区分；上传后截图确认预览图已出现（检查 `img` 尺寸大于 40px）。
- 上传失败先重新观察页面，不要盲目重复注入。

## 6. 广告位核对

- 编辑器下方「广告 / 程序化广告」区，内含三个标签页：文中广告、留言区广告、关键词广告。
- 逐项核对 radio 选中态：
  - 文中广告：展示（一般为「智能插入」），不要选「不展示文中广告」；
  - 留言区广告：「展示留言区广告」；
  - 关键词广告：「展示关键词广告」。
- 文中广告页可勾选「保存为默认设置」，让后续新内容沿用。
- 广告是否实际展示由系统按内容与真实互动自然匹配，不能靠刷留言触发。

## 7. 留言管理边界

- 后台「互动管理 → 留言」只能查看、精选、回复**真实读者已提交**的留言；作者不能在此主动给自己文章发布新留言。
- 不代录入/代提交安排好的留言，不做自评凑评论数。需要作者寄语或回复话术时，只产出文案，由用户本人处理。

## 8. 常见问题

- `BU_REF_STALE`：导航/跳转后旧 ref 失效，重新 `bu.snapshot()` 取新 ref。
- `BU_REF_SHAPE`：传了 CSS/`#id` 给 `bu.type`/`bu.click`；改用 JS 或新 snapshot 的 `nN` ref。
- 页面超时（`BU_NAV_WAIT_TIMEOUT`）：先 `page_info()`/snapshot 看实际状态，再决定是否重试。
- 发表等最终按钮：只核对内容、交还用户点击，不替用户提交。
