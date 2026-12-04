# Google Cookie Exporter

这是一个 Chrome 扩展压缩包及其简体中文使用说明。扩展用于读取当前 Chrome 配置文件中的 Google 登录 Cookie，并将其导出为 JSON，供本人授权的本地工具使用。

> **安全提示**：Cookie 文件等同于登录凭证。只在自己的账号和设备上使用。不要把导出的 JSON 发给他人、提交到 GitHub、上传到网盘或粘贴到聊天中。本仓库只放扩展程序压缩包和本说明，不应存放任何导出的 Cookie 文件。

## 从 GitHub 下载

这个仓库目前是私有仓库，只有仓库所有者和已获准的协作者登录后才能查看和下载。如果对方打不开仓库页面，需要先获得仓库访问权限。

最简单的方式是点击下面的链接直接下载扩展压缩包。

[点击下载 google-cookie-extension.zip](https://github.com/run188/google-cookie-extension/raw/refs/heads/main/google-cookie-extension.zip)

也可以在仓库文件列表中点击 `google-cookie-extension.zip`，再点击文件页面上的下载按钮。绿色“Code”菜单里的“Download ZIP”下载的是整个仓库快照，解压后还要再解压里面的 `google-cookie-extension.zip`。

## 安装

1. 下载 `google-cookie-extension.zip` 并解压。
2. 在 Chrome 地址栏打开 `chrome://extensions`。
3. 开启右上角的“开发者模式”。
4. 点击“加载已解压的扩展程序”，选择刚解压后包含 `manifest.json` 的文件夹。
5. 确认扩展出现在列表中，再从工具栏打开它。

扩展申请了读取 Cookie、监听 Google 网络请求、使用本地扩展存储和下载文件等权限。安装前请确认代码来源可信。建议使用单独的 Chrome 配置文件和自己的测试账号。

## 使用

1. 在该 Chrome 配置文件中登录自己的目标 Google 账号。
2. 点击工具栏中的扩展图标，查看账号和会话状态。需要时点击“刷新”。
3. 当前账号满足检查条件时，点击账号旁的导出按钮。若页面提示需要同步，扩展会打开 Google Play 和 Payments 页面检测会话，检查通过后自动下载。
4. 导出文件默认保存到 `下载/google_cookies/`，文件名为 `<邮箱>_cookies.json`。
5. 只将文件交给自己信任且确实需要此格式的本地工具。完成后删除文件，并结束不再需要的 Google 登录会话。

如果检查失败，先确认目标账号在当前 Chrome 配置文件中处于登录状态，再刷新扩展并按界面提示访问相关 Google 页面。不要通过复制他人的 Cookie 绕过登录或账号验证。

## 导出文件格式

此压缩包的代码会导出一个 JSON 对象，其中包含 `email`、`authuser`、`exported_at` 和 `cookies` 字段，Cookie 数组位于 `cookies` 字段中。接入工具前请核对其所需格式。

## 移除扩展

在 `chrome://extensions` 中找到该扩展并点击“移除”。如果曾导出 Cookie 文件，请另外删除下载目录里的文件，并退出或撤销不再需要的账号会话。

## 此压缩包的核对记录

压缩包内的 `manifest.json` 标记版本为 `1.0.0`，而原始 README 的更新记录写到了 `1.3.6`。原始 README 还描述了导出范围选择，但当前弹窗界面没有对应选项。使用前应以实际压缩包代码和 Chrome 界面为准。