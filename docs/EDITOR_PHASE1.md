# 众人官网发布后台第一期

2026-12-16，本地待验收。只适用于众人站的 SQLite 库（zw_ 前缀），不覆盖志远。勾选隐私后确认发布才替换公开版；存草稿、恢复版本、回收站还原均不发布。

## 试用顺序

1. 用本机隔离站登录。分别打开“新闻资讯”和“服务案例”，按编号或关键词查一篇旧稿。点开右侧历史版本。升级前的内容在首次修改时自动备份。
2. 粘贴两段文字并只改一处日期。停下输入 3 秒，确认“已保存”时间变化后刷新，核对正文、摘要。继续输入时最长 30 秒尝试一次。网络断开或登录失效时保留当前页，重试成功前不要关闭。
3. 插图、填图注，点图可上移、下移、改替代文字。选择封面。退回预览后比较线上版。电脑和手机用前台模板，列表卡片是摘要示意。预览禁用脚本和站外请求，历史外链图可能不显示，发布前核实。
4. 在隔离站确认发布，再从历史选择“恢复为草稿”。核对旧版确实只进工作稿。在带“本机试用环境”提示的后台，“复制网址”和“查看已发布页面”指向隔离站；正式站采用配置的对外域名。
5. 下架、移入回收站、还原，确认访客仍无法打开。合并新闻跳转及其主文受到保护。

## 本地验证与待验收范围

- tests/EditorialTest.php：重复迁移，公开读取，草稿与历史恢复，双窗口冲突，模拟事务失败回滚，纯图与空正文，历史查询，合并跳转，原接口发稿后修改与重放。
- tests/AdminCaseEditorTest.cjs：隔离 PHP 服务、临时 SQLite 副本、无头 Chrome。包含 T01–T07 的主要浏览器路径、无输入事件修改、日期粘贴、图片重试、断网恢复和前台可见性。T08 同时使用原 GEO 服务与 HTTP 测试。
- 本地公开样本中 187 篇已发布新闻、25 篇案例，模拟追加段落的服务端检查均通过，未写入原库。旧 UEditor 图片和外部图片只允许沿用该稿原引用，不代表文件在线。新配图通过本站上传。
- Safari 已实测案例行内粘贴、手动保存、刷新回读和整页预览；还需单独复测只靠自动保存、图文与断线等其他交互。需由运营人员在隔离库独立试发并恢复一篇新闻及案例。未验证生产环境缓存或做生产迁移。

## 验证命令

使用安装了 PDO SQLite、DOM、fileinfo、mbstring 的 PHP 和本地 Playwright、Chrome。测试不依赖正式账号。

```sh
php tests/EditorialTest.php
php tests/CasePresentationTest.php
php tests/BaiduUrlPushTest.php
php tests/GeoNewsPublisherTest.php
php tests/GeoPublishHttpTest.php
PLAYWRIGHT_MODULE=/absolute/path/to/playwright node tests/AdminCaseEditorTest.cjs
PLAYWRIGHT_MODULE=/absolute/path/to/playwright node tests/AdminCaseEditorTest.cjs --toolbar
PLAYWRIGHT_MODULE=/absolute/path/to/playwright node tests/AdminCaseEditorTest.cjs --toolbar --webkit
```

工具栏专项测试分别使用 Chrome 和 Playwright WebKit（需先安装该内核）。测试选区、标题、列表、对齐、链接、撤销重做、Word 样式、保存回读和预览。WebKit 不等同于 Safari 实机。若沙箱不派发粘贴事件，“纯文本粘贴”改用独立输入框。

## 上线与回退

1. 在隔离库先演练，正式切换前暂停后台和接口写入。备份代码、SQLite 一致性快照、上传目录、私有图片和配置，并验证副本可读。检查 PHP-FPM 和 CLI 都有 SQLite JSON、DOM、fileinfo、mbstring，Web 根目录为 public，数据库目录与 public 分离。
2. 核对实际数据库路径，先在副本执行两次 `php scripts/migrate-editor.php /absolute/path/to/site.sqlite`，确认无重复编号。生产需另行批准，再对备份过的实际库执行同一命令。006_editor.sql 新增工作稿、版本、图片引用表和唯一索引，不批量改写正文。未迁移时内容后台返回 503。
3. 新图片在数据库同级 editor-media/ 下，必须可写且部署时不得覆盖或删除。/content-image/ 路径经 PHP 校验公开引用，不能直接映射到私有目录。后台、预览、私有图片不得缓存；若使用额外页面缓存需联动清理并复查下架。旧 /upload/ 文件保留。
4. 原子切换代码，不与旧编辑器并行写入。检查后台列表、旧网址、有效合并重定向、未登录的草稿/预览/图片、Sitemap。恢复接口和人工写入后复核首笔发布结果。
5. 出现异常先停写，保存新增记录与图片。回退编辑入口时保留新表、私有图片读取和公开访问限制；旧版本不支持这些接口时保持只读，先在副本核对差异。不要用旧数据库直接覆盖新数据。
