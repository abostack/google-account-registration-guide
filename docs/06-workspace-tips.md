---
layout: default
title: Gmail 别名与 Workspace 技巧
nav_order: 6
---

# Gmail 别名与 Workspace 技巧

Gmail 地址变体适合分类邮件和设置过滤器，但它们不是独立账号，也不适合用来规避服务的账号数量或资格限制。Google Workspace 的别名与个人 Gmail 的规则不同。

## 个人 Gmail 的 `+` 地址

许多 Gmail 地址可以在用户名后添加 `+标签`，例如：

```text
原地址：name@gmail.com
分类地址：name+receipts@gmail.com
```

邮件仍会送到原邮箱。可以使用不同标签注册通讯、整理账单通知或创建过滤器。发送方可能会看到这个带标签的地址；部分网站不接受带 `+` 的地址，因此遇到这种情况应使用服务允许的地址，不要尝试绕过其校验。

在 Gmail 网页版创建过滤器：

1. 在搜索框中输入 `to:name+receipts@gmail.com` 并执行搜索。
2. 打开搜索选项或过滤器菜单，检查匹配结果。
3. 选择创建过滤器，并设置标签、归档或标记重要等操作。
4. 保存后用一封测试邮件确认规则符合预期。

## `@gmail.com` 地址中的点号

对 `gmail.com` 个人地址，用户名中的点号通常不区分投递地址。例如，`first.last@gmail.com` 与 `firstlast@gmail.com` 会投递到同一邮箱。这个规则不适用于所有邮件服务，也不能创建新的 Google 账号或新的邮箱。

## Google Workspace 管理员可用的别名

Workspace 管理员可为用户添加备用邮箱别名（例如 `sales@example.com`），邮件投递到该用户的主收件箱。管理员通常在 Google 管理控制台的“目录 / 用户”中选择用户并添加备用邮箱；具体菜单可能随版本变化。别名通常不是单独的 Google 账号或独立登录身份。

- **个人 Gmail 用户：** 不能通过管理控制台给 `@gmail.com` 账号创建 Workspace 类型别名。
- **自定义域名邮箱：** 需要域名和有效的 Workspace 组织；由拥有相应权限的管理员操作。
- **多个团队收件人：** 若需求是多人共同收发，应评估 Google Groups、委派或共享收件箱方案，而不是把一个人的密码共享给全员。
- **发送邮件：** 某些组织可在 Gmail 设置中配置“以其他地址发送”，但须先验证该地址并遵守管理员邮件策略。

## 实用安全与整理技巧

- 用过滤器和标签按用途整理通知；定期检查过滤器，避免误归档安全提醒。
- 开启重要安全通知，并确保恢复邮箱不是只依赖同一个账号。
- 管理员应为用户分配最小必要权限，离职或角色变化时及时回收访问。
- 对外发布的联系地址可单独设置过滤器，但不要把它当作防垃圾邮件或身份验证的安全屏障。

### 官方参考

- [Gmail 地址中的点号](https://support.google.com/mail/answer/7436150?hl=zh-Hans)
- [创建 Gmail 过滤器](https://support.google.com/mail/answer/6579?hl=zh-Hans)
- [为用户添加备用邮箱地址（管理员）](https://support.google.com/a/answer/33327?hl=zh-Hans)
