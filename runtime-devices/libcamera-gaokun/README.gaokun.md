# libcamera-gaokun

基于AOSC官方`aosc-os-abbs`的`1455c7aba657718f19fa5c3488923606b67a03ad`
中libcamera 0.8.0配方，保留官方arm64自动管线、GStreamer、cam、qcam、
V4L2兼容层及签名IPA支持。包与`libcamera`冲突并提供对应版本的虚包，
不是可并存的独立ABI。

高锟补丁固定取自`vahiru/gaokun-android`的
`af9b6aab43941e6ac6b5e2b8b7146cba600b2536`。
18条来源中保留17条，原0009的饱和像素AWB过滤及有效样本计数已在0.8.0实现，
保留上游95%阈值，不重复叠加。原有编号及顺序不变。

适配均位于对应补丁内：

- 0011保留0.8.0软件ISP镜头阴影参数，使用`activeArea.size()`，
  为新增的`phaseDetectPixels`提供默认初始化以通过GCC严格编译。
- 0016使用0.8.0的`AeFlickerModeOff`和`AeFlickerModeManual`枚举名。
- 0018使用0.8.0的`activeArea.size()`。

补丁保留原作者、标题和正文；原文件无Date时使用其在安卓仓库的引入提交作者日期，
并在补丁中明确记录。详细来源见`gaokun-sources.json`。

不复制Android.bp、安卓config.h或`/vendor`路径，不启用
`LIBCAMERA_IPA_TRUST_UNSIGNED`。Bionic条件代码在glibc上不生效。
Autobuild剥离ELF符号后，额外filter重新签名全部IPA并逐个执行`ipa_verify`；
避免上游Meson安装时生成的签名被后续剥离操作破坏。

需配套内核CAMSS/IFE的参数、统计、双IFE及显示输出支持。
内核与用户态`ife17x-config.h`必须相同；本轮验证SHA256：
`773db0695f127a742ccb7ff89c3299a19dc7a6388c592166e211529f903698fe`。

保留官方`Breaks: pipewire (<= 1.6.10)`。不能在现有PipeWire 1.6.9系统上
直接替换libcamera 0.7.2；需要升级到兼容版本，或另行针对0.8.0重建PipeWire。
不要绕过包依赖检查来强行安装。

本包不包含Android AIDL Camera HAL，因而不能把安卓HAL中的完整自动对焦、
JPEG或闪光灯策略视为Linux侧已经完成。编译和IPA签名验收不等于实机采集验收。
