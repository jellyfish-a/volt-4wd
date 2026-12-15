# 电光四驱 iOS 壳

这是把 volt-4wd 的离线 HTML 游戏装进 WKWebView 的 iOS 工程。原仓库没有现成 IPA。

## 生成未签名 IPA
1. 在 GitHub 新建一个仓库，把本文件夹全部文件上传到仓库根目录（包括 `.github`）。
2. 打开仓库的 Actions，运行 **Build unsigned IPA**（push 到 main 也会自动运行）。
3. 运行完成后，在该次运行页面底部下载 `Volt4WD-unsigned-ipa`，里面是 `Volt4WD-unsigned.ipa`。
4. 未签名 IPA 不能直接安装，需要用你自己的证书/自签工具签名后再装（例如 AltStore、SideStore、ESign 等，按你现有方式）。

编译时从 Xzhisan/volt-4wd 的 v1.0.0 Release 下载离线游戏本体（合成配乐版），许可证见 `LICENSE-volt-4wd.txt`。

<!-- build trigger 2026-12-15 -->
