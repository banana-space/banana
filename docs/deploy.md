# 服务器部署

站点 `https://bananaspace.org/`：Apache 提供静态文件，`/api/` 转发到 API。服务器定时拉取 GitHub 上的 `banana-space/banana`，有新的提交就完整构建并发布。本文的文件都在 `deploy/` 中（Apache 配置除外，见下）。

## 布局

```
~/banana/                      运行服务的普通用户
  build/                       拉取、完整构建（含 .build/ 缓存）
  live/                        API 在此运行，只在构建成功后切换到新的提交
  api.env                      API 的密钥（权限 600）
  failed                       最近一次构建失败的提交（成功后删除）
  started                      API 最近一次启动时的提交
/var/www/banana/               归同一用户所有，部署不需要 root
  releases/<提交>/              每次构建的 public/，与上一版相同的文件为硬链接
  current -> releases/<提交>    Apache 的 DocumentRoot
/var/www/html/errors/          维护页面
```

`deploy/deploy.sh` 由 systemd 的用户定时器每次部署结束两分钟后运行一次：

1. `build/` 取得 `main` 的最新提交；与 `current` 相同则跳过。
2. 完整构建（`npm run build`，`package-lock.json` 变化时先 `npm ci`），只带 `api.env` 中的 `BANANA_GITHUB_TOKEN`：页面历史中每次修改的作者向 GitHub 读取（见 [开发文档](README.md)），新合并的 PR 每个两个请求，结果存在 `build/.build/github-authors.json`。失败时记下这个提交，不再重试，直到出现更新的提交；站点与 API 保持原来的版本。
3. 复制到 `releases/<提交>/`，原子切换 `current`，Apache 不需要重新加载。
4. `live/` 切换到同一提交，重启 API（约 10 秒）。构建期间 API 一直运行旧版本：它读取自己工作目录中的内容，所以两个工作目录必须分开。
5. 只保留最近 3 个版本。

每一步都可以重复：中断后再次运行时从未完成的一步继续。

## 准备

1. **服务器软件**：Node.js 22（22.22.2 或更新）、24（24.15 或更新）或 26 以上，Git、rsync、OpenSSL。内存：API 约 0.6 GB（以 `--max-old-space-size=512` 运行，见 [预览与在线编辑](preview.md)），完整构建期间更多（单个进程最多约 1.9 GB），4 GB 的服务器应加 2–4 GB 交换空间，第一次构建时观察 `free -m`。磁盘：每个工作目录的 `.build/` 数 GB，每个版本约 500 MB（硬链接后增量很小）。
2. **仓库**：在 GitHub 上为 `main` 设规则：只能经 PR 合并、需要审阅、禁止强制推送。合并即发布，审阅就是发布前的检查；机器人令牌有写权限，这条规则也防止它直接写入 `main`。
3. **GitHub 登录与提交**：按 [在线编辑的 GitHub 设置](editor-setup.md) 的“正式部署”建 OAuth App（回调 `https://bananaspace.org/api/auth/callback`）与机器人令牌。
4. **域名**：为 `bananaspace.org` 加 A/AAAA 记录（根域名不能用 CNAME），`www` 保留。生效后取得同时包含两个名称的证书：`sudo certbot certonly --apache -d bananaspace.org -d www.bananaspace.org`。

修改时间取自 Git 历史（见 [开发文档](README.md#其他约定)），所以工作目录必须是完整的克隆，不能用 `--depth`。

## 安装

以运行服务的普通用户（不是 root）执行：

```sh
git clone https://github.com/banana-space/banana.git ~/banana/live
~/banana/live/deploy/install.sh
```

`install.sh` 克隆 `build/`；用 sudo 建立 `/var/www/banana`（归本用户所有）并执行 `loginctl enable-linger`（用户单元在未登录时也运行）；生成 `api.env`（会话密钥已随机生成）；安装并启用 `banana-api.service`、`banana-deploy.service`、`banana-deploy.timer`。可以重复运行；修改了 `deploy/` 中的单元文件后，重新运行它以安装新的版本。

然后：

1. 在 `~/banana/api.env` 中填写 GitHub 的三个值。
2. 第一次部署（完整构建，要编译全部 TikZ 图形，需要几分钟以上），之后开始定时检查：

   ```sh
   systemctl --user start banana-deploy
   systemctl --user start banana-deploy.timer
   ```

3. 换上站点配置（见下），试用：页面与搜索；用 GitHub 登录；在编辑器中提交一次修改，确认仓库中出现 PR；合并它，几分钟后站点更新。

`node` 不在 `/usr/local/bin` 或 `/usr/bin` 中时（例如用 nvm 安装），修改两个 service 文件的 `PATH`。

## Apache

站点配置 `deploy/apache-site.conf` 不在仓库中（已被 git 忽略，由管理员保存，手动复制到服务器）。它是完整的站点配置：`http://` 与 `www` 永久跳转到 `https://bananaspace.org/`；静态站点；`/api/` 转发到 `127.0.0.1:8787`；维护页面 `/errors/`；旧站（MediaWiki，已于 2026 年底停用）的地址，见下。需要 `a2enmod ssl rewrite proxy proxy_http deflate remoteip`。

- **读者的地址**：站点在 Cloudflare 之后。必须用 mod_remoteip 取得读者的地址（`RemoteIPHeader CF-Connecting-IP`），并且只信任 Cloudflare 的地址段（`RemoteIPTrustedProxy` 或 `RemoteIPTrustedProxyList`，地址段见 Cloudflare 的网站）；API 依赖这一点。
- 维护 cookie 的值不进仓库：在服务器上建 `/etc/apache2/conf-enabled/banana-secrets.conf`（权限 600），写一行 `Define BANANA_MAINTENANCE_COOKIE <值>`。

旧站的地址：

- `/wiki/<页面>`：名称相同的条目，Apache 自动补上末尾的 `/`；名称是某个条目的别名时跳转到该条目（见下）；其余显示 404 页面。
- `/legacy/wiki/<页面>`（旧站停用前的只读地址）跳转到 `/wiki/<页面>`，`/legacy/` 跳转到首页。
- 其余 `/legacy/…` 与 `/w/…`（`index.php`、`api.php`、图片等）返回 410，表示已永久删除。

### 别名跳转

条目的别名（front matter 的 `aliases`）在站内链接中直接指向条目；直接访问别名的地址 `/wiki/<别名>/` 时由 Apache 跳转到条目，地址带上 `?from=<别名>`，与站内链接一样在条目顶部显示“重定向自”。别名的地址按新建条目时的目录名规则（`directoryName`，公式转为纯文本）得到，空格改为 `_`，因此通常与别名本身一致。构建生成对照表 `alias-redirects.txt`（每行“别名地址 条目地址”，由 `scripts/site/templates/outputs.mjs` 的 `aliasRedirects` 输出），在站点配置的 `bananaspace.org` 虚拟主机中加入：

```apache
RewriteEngine On
RewriteMap wikialias "txt:/var/www/banana/current/alias-redirects.txt"
RewriteCond %{DOCUMENT_ROOT}$1 !-d
RewriteCond ${wikialias:$1} ^([^?]+)\?(.+)$
RewriteRule ^(/wiki/[^/]+?)/?$ %1?%2 [R=302,NE,L]
```

- 存在的页面优先：第一个条件排除已有的目录，对照表只在其余地址上查找。
- 第二个条件把条目地址与 `from=…` 分开，跳转目标中的 `?` 写在规则里：Apache 2.4.60 起拒绝来自反向引用的 `?`（错误 AH10508）。
- `RewriteMap` 只能写在服务器或虚拟主机配置中，不能写在 `.htaccess` 或 `<Directory>` 中。mod_rewrite 在对照表文件的修改时间变化时重新读取它，所以切换 `current` 之后立即生效，不需要重新加载 Apache。
- 使用 302 而不是 301：别名以后可能成为独立的条目，浏览器会长期缓存 301。MediaWiki 的重定向页面也不是永久跳转。
- `npm run serve` 读取同一张对照表，以同样的方式跳转。以上规则已在本地用 Apache 2.4.69 验证，包括切换 `current` 后读取新的对照表。

## 日常

- **日志**：`journalctl --user -u banana-deploy`（部署与构建输出）、`journalctl --user -u banana-api`（API）。`systemctl --user list-timers` 显示下一次检查的时间。
- **立即部署**：`systemctl --user start banana-deploy`。
- **构建失败**：站点保持原来的版本，失败的提交记在 `~/banana/failed`。推送修复后自动部署；要重试同一提交（例如失败是因为网络），删除这个文件。常见的原因是 TikZ 图形编译超时：完整构建中每张图最多 60 s（`npm run build -- --tikz-timeout <秒>` 可以改变），服务器比编写时的电脑慢几倍，见 [TikZ 图形](tikz.md#缓存与构建时间)。
- **回退**：在 GitHub 上 revert 有问题的提交。直接改 `current` 只是临时的，下一次检查会重新发布 `main`。
- **令牌到期**：机器人令牌有有效期，到期前在 GitHub 上重新生成，写入 `api.env`，再 `systemctl --user restart banana-api`。
- **修改部署脚本**：`deploy.sh` 从 `live/` 运行，随部署更新；单元文件修改后须在服务器上重新运行 `install.sh`。
