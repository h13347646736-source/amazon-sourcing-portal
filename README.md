# 开品补货协同系统

在线版网页由 GitHub Pages 托管，登录、数据库、权限和图片由 Supabase 提供。

- 在线地址：https://h13347646736-source.github.io/amazon-sourcing-portal/
- Supabase 项目：`omdsrpsawfjzrqpiwqrb`
- 部署包：`deploy/portal-site.tar.xz.b64`

## 登录方式

系统使用“姓名 + 密码”登录，不需要邮箱。Supabase 会在后台把姓名转换为内部账号标识，成员不会看到该标识。

在 Supabase 的 `Authentication > Sign In / Providers > Email` 中必须关闭 `Confirm email`，否则注册时会提示仍需邮箱确认。

## 首次使用

1. 打开在线地址。
2. 点击“新成员注册”，填写姓名、密码并确认密码。
3. 管理员在 Supabase `Table Editor > profiles` 中设置第一位成员：
   - `role = admin`
   - `active = true`
4. 返回网页，使用姓名和密码登录。

## 成员管理

管理员登录后，在“团队成员”页面复制注册链接发给成员。成员使用姓名和密码注册后，管理员在网页内设置角色、开发代码和登录权限。

角色：

- 管理员：全部权限；
- 开发员：可编辑本人创建的业务记录；
- 运营员：可协同处理全部记录；
- 审核员：可协同处理全部记录。

## 安全说明

仓库中的 Supabase publishable key 是设计为公开的浏览器密钥，数据安全由 Supabase RLS 权限控制。不要将数据库密码、`service_role` 或 secret key 提交到仓库。
