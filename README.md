# 桔蜂菜单 · 3.5.0

[下载安卓安装包](https://github.com/run20years-sys/jufeng-menu-android/releases/latest/download/Jufeng-Menu.apk) · [在 iPhone 或 iPad 上打开](https://run20years-sys.github.io/jufeng-menu-android/) · [版本与校验文件](https://github.com/run20years-sys/jufeng-menu-android/releases/tag/v3.5.0)

桔蜂商品与动态餐单的本机编辑版，包含简餐、小吃、水吧、小吃与水吧组合。内置 138 款示例商品，可更换图片、试写字体、核对价格并全屏播放。上屏前请核对售价、规格与素材授权。

| 安卓 · 扫码下载安装包 | iPhone 和 iPad · 用 Safari 打开 |
| :---: | :---: |
| [<img src="install/android.svg" width="196" alt="安卓下载二维码">](https://github.com/run20years-sys/jufeng-menu-android/releases/latest/download/Jufeng-Menu.apk) | [<img src="install/ios.svg" width="196" alt="桔蜂主屏幕版二维码">](https://run20years-sys.github.io/jufeng-menu-android/) |

## 安卓

打开安装包，按系统提示完成安装。支持 Android 8.0 及以上，建议使用新版 Android System WebView。

已安装 1.1.1、3.3.0、3.3.1 或 3.4.0 的用户请直接覆盖安装。不要先卸载或清除数据。打开「旧版草稿」可进入原来的 59 套模板和本机草稿。原安卓固定下载码沿用同一个链接。

## iPhone 和 iPad

1. 用 Safari [打开桔蜂菜单](https://run20years-sys.github.io/jufeng-menu-android/)。
2. 轻点「分享」→「添加到主屏幕」，如果出现「作为网页 App 打开」，请打开该选项。
3. 从主屏幕打开桔蜂菜单。首次使用请保持联网，等页面显示「可离线」后再断网。

[可选主屏幕描述文件](https://run20years-sys.github.io/jufeng-menu-android/Jufeng-Menu.mobileconfig)只包含一个可移除的网页快捷方式，未签名。使用上面的 Safari 方式无需安装描述文件。

Release 内的 **Jufeng-Menu-unsigned.ipa** 是供开发者签名的 iOS 16+ 真机程序。未包含 Apple 签名和设备授权，不能直接点击安装。

## 保存与备份

点「保存」将草稿写入当前应用或浏览器。草稿不会自动同步到其他设备或门店后台。换手机、删除应用或清理网站数据前，请先在「备份与恢复」中导出可编辑副本。视频导出能力受系统和浏览器支持情况影响。

## 3.5.0 更新

- 选择「智能设计」，先预览本版四幕或单幕效果，再决定是否应用。按商品名、分类、冷热和价格选择题字、配色、主图布局、点缀和价签。可以保留原文案，应用后可撤销。
- 动效复检新增壶嘴特写。薄荷气泡水的出水口和水流使用同一定位点。另更新落冰、蒸汽、酥屑和茶汤混合。
- 「门店管理」可生成自建 HTTPS 源站的管理网址。手机浏览器登录该源站后才可配对电视、远程发布和查看播放状态。公开下载版只管理本机草稿，仓库不含门店数据或私有服务器。

## 联动调价

- 在当前商品下方点「联动调价」，也可以从商品中心点「调价」。选择本机门店，先看单价、双份价和套餐合计，再确认修改。可撤销，点「保存」后写入本机。
- 同店的水吧和组合菜单共用商品价格。单调一杯的价格时，已填写的双份总价保持不变。视频和图片中原有的文字请另行核对。
- 水吧海报可选一至三块落冰。薄荷气泡水支持短注、标准和长注，可用「动效复检」查看入水和收流。
- 首次启动需要准备字体和图片。看到加载提示时请等待菜单出现，首次联网打开网页版时请等到「可离线」。

## 兼容性与草稿

- 老款 WebView 缺少圆角绘图接口时，仍可绘制菜单。
- 设备不支持 GIF 逐帧解码时，菜单显示静态图，备份保留原始 GIF。
- 若显示「原草稿未读取」，程序会暂停写入。请先导出当前内容，关闭其他桔蜂窗口后重试。保存期间又做了修改，页面会继续提示「有修改待保存」。
- [查看版本校验、安卓覆盖安装和上线记录](https://github.com/run20years-sys/jufeng-menu-android/actions/runs/51917112649)

## 安装包校验

安卓包名为 cn.jufeng.menustudio，版本号为 30500。签名证书 SHA-256 为 c43fe4467ebe51276f207b7f82d032437ebb435507c2d17503cc6d825c3acb2e。

每一版安装包的文件摘要不同。可在对应版本的附件中下载 SHA256SUMS.txt 核对。
