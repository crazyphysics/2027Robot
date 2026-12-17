# FastDDS 多网卡定位器限制

## 现象

多网卡主机上，对端设备在持续发送 DDS 发现包，但本机 `ros2 topic list` /
`ros2 node list` 看不到对端的任何节点或话题，只能看到本机节点。

## 根因

ROS 2 Humble 默认使用 FastDDS。其默认配置 `max_unicast_locators = 4`，
限制每个远端实体保留的单播定位器数量（本机通告的定位器也受该上限影响）。

当主机上的候选接口超过 4 个时（例如 SHM + 物理网卡 + 虚拟网卡），
在接口枚举顺序中靠后的网卡地址不会出现在本机的 SPDP 发现包里。
对端只能按这些已通告的地址回送端点发现（SEDP）和用户数据；
如果实际通信的网卡未被通告，本机就收不到对端的节点/话题信息。

> 以下 IP 仅作为示例，不是固定值。
>
> 例：主机有 SHM、WiFi(`10.x.x.x`)、两张虚拟网卡(`192.168.x.1` ×2)、
> 有线网卡(`192.168.x.2`)，SPDP 只通告了前 4 个，有线网卡地址被截断。

## 配置

`fastdds-locators.xml` 把 `max_unicast_locators` 调到 8。不限制网卡，
WiFi / 虚拟网卡 / SHM 都保持原样。接口数量更多时可继续调大。

## 启用（按设备手动设置）

`launch.sh` 不内置该配置，需要的设备自行设置环境变量。

1. 启动前在工作空间根目录执行：

   ```bash
   export FASTRTPS_DEFAULT_PROFILES_FILE=$PWD/docs/fastdds-locators/fastdds-locators.xml
   ./launch.sh
   ```

2. ROS 2 CLI 的 daemon 是独立进程，也需要带同样的环境变量重启：

   ```bash
   ros2 daemon stop
   FASTRTPS_DEFAULT_PROFILES_FILE=$PWD/docs/fastdds-locators/fastdds-locators.xml \
     ros2 topic list --include-hidden-topics
   ```

   之后同一终端直接使用 `ros2` 命令即可。

> 所有需要参与跨设备通信的进程（launch 启动的节点、CLI 的 daemon、RViz 等）
> 都应带上该环境变量。

## 验证

```bash
ros2 node list
ros2 topic list --include-hidden-topics
```

应能看到对端节点和话题。

注意：`ros2 topic list` 默认会把名字中包含下划线开头段（如 `_action`）的
话题当作隐藏话题过滤，验证 action 话题时需要加 `--include-hidden-topics`。

## 停用

不需要该配置的设备不设置 `FASTRTPS_DEFAULT_PROFILES_FILE` 即可，不受影响。
若已设置，可 `unset FASTRTPS_DEFAULT_PROFILES_FILE` 后重启相关进程/daemon。
