骑士美居 iOS 原生工程（SwiftUI + WKWebView）

使用原始上传 ZIP 的本地网站文件，保留 65 页图册与中英文切换。新增原生图册、页码搜索、收藏、缩放与面积计算和系统分享。品牌页使用内置网页，不依赖 Cloudflare。图册照片为原资料转换。面积仅是几何参考。原网站咨询功能生成文本，不连接业务后台；WebView 内剪贴板功能需真机确认。

编译：在 Mac 安装当前适用的 Xcode，解压并打开 QishiHome.xcodeproj。选择 QishiHome scheme，Signing & Capabilities 勾选 Automatically manage signing，选择你自己的 Team，将示例 Bundle ID com.example.qishihome 改成唯一且属于你的 ID。选择 iPhone 模拟器运行测试，或连接授权的 iPhone。最低目标 iOS 16。

发布：选择 Any iOS Device (arm64) / Generic iOS Device，Product > Archive。Organizer > Distribute App：根据合法分发需求选择 App Store Connect/TestFlight，或已注册设备的 Ad Hoc/Release Testing 导出 IPA。App Store Connect 路线通常上传 archive 构建而非直接给公众 IPA 文件。非公开分发需审核与批准。

本工程仅完成源码制作与静态检查，不是已编译的 IPA。当前 Linux 环境没有 Apple iOS SDK、Xcode 或签名证书，不能验证构建或真机运行。Cloudflare 不提供签名。请不要分享私钥或账号密码。
