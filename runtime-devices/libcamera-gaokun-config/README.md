# Gaokun3 libcamera管线配置

此包依赖`libcamera-gaokun>=0.8.0-2`，安装
`/etc/libcamera/configuration.yaml`，优先匹配`qcom-ife`，无法匹配时回退到`simple`。
配置文件由dpkg作为conffile管理，升级时保留用户修改。

用户级`$XDG_CONFIG_HOME/libcamera/configuration.yaml`（默认
`~/.config/libcamera/configuration.yaml`）优先于系统配置，且不与系统配置合并。
环境变量`LIBCAMERA_PIPELINES_MATCH_LIST`优先于配置文件。

安装后重新打开相机应用。已有PipeWire/WirePlumber进程需要重启或重新登录，
但此包不会自动重启服务，以免打断音频。可用不带环境覆盖的`cam -l`检查管线。
本配置只选择管线，不改变自动对焦模式或增加其他相机功能。
