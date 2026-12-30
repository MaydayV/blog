# WordPress 安全加固 + 首页 SEO 修复实操指南（Suntekai）

> 目标：按步骤完成你站点当前已发现问题的修复，并能自己验证是否生效。  
> 适用：Nginx + WordPress（已检测到 Rank Math、LiteSpeed Cache、Site Kit）。

---

## 0. 先读这段：执行顺序

请按下面顺序做，不要跳：

1. 备份（数据库 + `wp-content` + Nginx 配置）
2. 做安全项（`readme.html`、`xmlrpc.php`、安全响应头）
3. 验证安全项
4. 做首页 SEO（H1/Title/Meta）
5. 验证 SEO 项
6. 在 Search Console 提交复检

---

## 1. 备份与回滚（必须）

### 1.1 备份 WordPress 文件
- 备份目录：`wp-content/`
- 至少包括：`uploads/`、`plugins/`、`themes/`

### 1.2 备份数据库
- 用宝塔/面板导出，或 `mysqldump`

### 1.3 备份 Nginx 配置
- 复制当前站点配置文件（例如：`/etc/nginx/conf.d/xxx.conf`）
- 另存一个时间戳版本

### 1.4 回滚原则
- 每做完一项就验证
- 某项异常就只回滚该项配置，不要全站回滚

---

## 2. 安全加固（可直接执行）

## 2.1 封禁 `readme.html`（信息泄露）

### 为什么要做
`/readme.html` 会暴露 WordPress 指纹信息，给攻击者做版本和漏洞匹配提供线索。

### 怎么做（Nginx）
在站点 `server {}` 块中加入：

```nginx
location = /readme.html {
    deny all;
    return 404;
}
```

### 应用配置
```bash
nginx -t && nginx -s reload
```

### 验证
```bash
curl -I https://www.suntekai.com/readme.html
```
预期：`403` 或 `404`（任一即可）。

---

## 2.2 禁用 `xmlrpc.php`（不用就关）

### 为什么要做
`xmlrpc.php` 常用于暴力破解放大和历史攻击链入口。若不用 Jetpack/远程发布，建议直接关。

### 怎么做（Nginx）

```nginx
location = /xmlrpc.php {
    deny all;
    return 403;
}
```

### 应用配置
```bash
nginx -t && nginx -s reload
```

### 验证
```bash
curl -I https://www.suntekai.com/xmlrpc.php
```
预期：`403`。

> 如果你确实依赖 Jetpack，改为仅允许指定 IP 访问，不要全放开。

---

## 2.3 增加关键安全响应头

### 为什么要做
减少点击劫持、MIME 嗅探、隐私泄露等风险。

### 怎么做（Nginx）
在 HTTPS 站点 `server {}` 中添加：

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

你已启用 HSTS（保留即可）：

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

### 应用配置
```bash
nginx -t && nginx -s reload
```

### 验证
```bash
curl -I https://www.suntekai.com/
```
检查响应头里有以上字段。

---

## 2.4 WordPress 管理基线

### 必做项
- 升级 WordPress 核心到最新稳定版
- 升级主题/插件（尤其安全和 SEO 插件）
- 删除不用插件和主题
- 开启管理员 2FA
- 关闭后台在线文件编辑

在 `wp-config.php` 增加：

```php
define('DISALLOW_FILE_EDIT', true);
```

---

## 2.5 登录面防护（建议）

- 接入 Cloudflare/WAF（有条件必须上）
- 限制登录尝试次数
- 强密码策略
- 定期审计管理员账号

---

## 3. 首页 SEO 修复（重点：H1 问题）

你当前问题是：**Logo 被包在 `<h1 class="logo">...</h1>`，且 H1 无可读文本**。  
这不是正文主题 H1，不利于首页主题识别。

## 3.1 修复目标

1. Logo 不占用 H1（改成 `div`/`span` 包裹）
2. 首页正文首屏有且仅有 1 个可读 H1
3. Title 不堆词，控制长度

---

## 3.2 先尝试“主题设置”无代码改法

路径通常在：
- `外观 > 自定义 > Header` 或 `Logo`
- 查找项：`Logo Tag` / `Site Title Tag` / `Header Logo HTML Tag`

### 操作
- 将 Logo 包裹标签从 `H1` 改成 `div`（或 `span`）
- 保存并清缓存

### 验证
查看源码，确认不再出现：

```html
<h1 class="logo">...</h1>
```

---

## 3.3 若主题无该选项：用子主题改 `header.php`

> 不要改父主题，升级会被覆盖。

### 步骤 A：创建并启用子主题
- 在 `wp-content/themes/` 下创建子主题目录
- 配置 `style.css` 与 `functions.php`
- 启用子主题

### 步骤 B：覆盖 header 模板
- 从父主题复制 `header.php` 到子主题
- 搜索 `h1 class="logo"`（或 logo 附近输出）
- 将：

```html
<h1 class="logo"> ... </h1>
```

改成：

```html
<div class="logo"> ... </div>
```

### 步骤 C：清缓存并验证
- 清 WordPress 缓存 + CDN 缓存
- 前端查看源码确认已生效

---

## 3.4 给首页正文添加“真实 H1”

在首页 Hero 主视觉区加一个明确 H1（可见文字），例如：

```text
OEM/ODM POS, Kiosk & Biometric Hardware Manufacturer
```

### 注意
- 首页只保留一个主 H1
- H1 放在正文首屏，不放在 logo

---

## 3.5 修复 Title / Meta（Rank Math）

路径：`Rank Math > Titles & Meta > Homepage`

### 推荐文案（可直接用）

**Title（50–60）**
```text
OEM/ODM POS & Biometric Hardware Manufacturer | SUNTEK
```

**Meta Description（150–160）**
```text
SUNTEK is an OEM/ODM hardware manufacturer since 2010, delivering POS terminals, kiosks and biometric devices to 80+ countries with end-to-end customization.
```

### 原则
- 不要堆关键词
- 一句话说明“你是谁 + 提供什么 + 覆盖范围”

---

## 3.6 语言/国际化一致性

你现在页面存在中英混合信号。处理建议：

- 如果主站主语言是英文：确保 `<html lang="en">` 与 OG 语言一致
- 如果有多语言站点：再上 `hreflang`
- 没有多语言时，不要硬加一堆 hreflang

---

## 4. robots 与 sitemap 策略确认

你当前 `robots.txt` 屏蔽了：
- `/category/`
- `/author/`
- `/blog/tag/`

这本身不是错。关键看策略：

- 如果这些页不做 SEO：保持屏蔽
- 如果这些页要拿流量：
  1) 放开抓取
  2) 补足内容质量
  3) 避免薄内容和重复页

---

## 5. 全量验收清单（做完打勾）

### 安全验收
- [ ] `/readme.html` 返回 403/404
- [ ] `/xmlrpc.php` 返回 403（或按白名单限制）
- [ ] 首页响应头有 XFO / XCTO / Referrer-Policy / Permissions-Policy / HSTS
- [ ] 核心/主题/插件全部最新稳定版

### SEO 验收
- [ ] Logo 不再使用 H1 包裹
- [ ] 首页正文存在且仅存在 1 个可读 H1
- [ ] 首页 Title 控制在 50–60，且不堆词
- [ ] Homepage Meta Description 已更新且唯一
- [ ] `robots.txt` 与实际 SEO 策略一致
- [ ] sitemap 可访问并已提交 Search Console

---

## 6. Search Console 收尾（必须做）

1. 打开 GSC 的“URL 检查”
2. 检查首页抓取状态
3. 请求重新编入索引
4. 观察 7–14 天：
   - 展现
   - 点击
   - 平均排名
   - 覆盖率问题

---

## 7. 常见坑（避免返工）

1. 只改了主题设置，没清缓存 → 前台看起来没变
2. 改了父主题 `header.php` → 主题更新后被覆盖
3. 把 logo 改成 div，但忘记补正文 H1
4. Title 改短了但变成品牌词堆叠，仍无排名收益
5. robots 放开后没做质量，导致索引垃圾页

---

## 8. 你可以直接照着执行的最短路径（TL;DR）

1. Nginx 封 `readme.html` + `xmlrpc.php`
2. Nginx 加 4 个安全头
3. 主题里把 logo 包裹标签从 H1 改 div（无选项就子主题改 `header.php`）
4. 首页 Hero 补一个真实 H1
5. Rank Math 改首页 Title/Description
6. 清缓存 + curl 验证 + GSC 复检

---

如果你要，我可以下一步直接给你：
- **子主题最小文件模板（`style.css` + `functions.php`）**
- **`header.php` 的精确替换示例（按常见主题写法给你可粘贴版本）**
