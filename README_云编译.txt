骑士美居 — Codemagic 云编译配置

1. 解压本包，把根目录中的 QishiHome、QishiHome.xcodeproj、codemagic.yaml 等文件上传到自己的私有 Git 仓库（例如 GitHub）。不要上传签名密钥。
2. 在 https://codemagic.io/ 注册并授权访问这个仓库，添加应用，选择 codemagic.yaml。
3. 先运行 compile-check：无需苹果签名，只用于实际编译检查；其 .app 不能供客户安装。
4. 注册/登录 Apple Developer Program。通过 Apple Developer 网站注册 Bundle ID com.example.qishihome（这是示例 ID，若已被占用，请在 project.pbxproj 的两处 PRODUCT_BUNDLE_IDENTIFIER 和 codemagic.yaml 的 bundle_identifier 同时换成自己的唯一 ID）。
5. App Store Connect 创建骑士美居 app 记录，选择同一 Bundle ID。
6. 在 App Store Connect 的 Users and Access / Integrations 创建专用 API key，按 Codemagic 文档配置 Team integrations / Developer Portal，集成名称 qishi-apple。密钥只上传至受信任服务，不要发聊天或提交仓库。
7. Codemagic Team settings / Code signing identities 生成或上传 Apple Distribution 证书，并取得匹配 Bundle ID 的 App Store provisioning profile。
8. 运行 signed-release：通过后产出 IPA 并上传 App Store Connect（不会自动提交审核或发布）。若重复上传，确认 BUILD_NUMBER 大于此前版本构建号。
9. 外部测试：在 App Store Connect 设置 TestFlight 外部测试组并提交测试审核，批准后创建公开邀请链接。长期面向客户：补齐隐私政策、截图、资料并提交 App Review；若面向有限受众且符合条件，可另外申请 Unlisted App。
10. 将最终 Apple 下载/邀请链接放到现有 Cloudflare 网站。App Store 签名 IPA 文件本身不能作为普通 iPhone 的任意网页直装包。

本配置未在 Mac 上实际运行。未生成 IPA，未签名，未获得真实下载链接。
官方文档：https://docs.codemagic.io/yaml-quick-start/building-a-native-ios-app/
