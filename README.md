# BLE 蓝牙调试工具（Android）
基于 **Qt 6.8 + QML + Qt Bluetooth** 的 BLE 中心设备（Central）调试 App。
可与 nRF Connect for Mobile（模拟外设）或其他 BLE 硬件进行双向数据收发。

## 功能

- 扫描周围 BLE 设备（显示名称、地址、广播中的服务 UUID，自动去重）
- 连接设备并自动发现所有服务/特征
- 自动订阅所有 Notify / Indicate 特征，接收推送数据并显示日志
- 向第一个可写特征发送数据
- 日志区自动滚动到底部、可清空

## 项目结构

```
ble/
├── CMakeLists.txt        # 构建配置（Quick + Bluetooth）
├── main.cpp              # 程序入口
├── Main.qml              # UI：扫描/连接/发送/日志
├── blebackend.h          # BLE 后端类声明
├── blebackend.cpp        # BLE 后端核心逻辑
└── android/AndroidManifest.xml  # Android 权限声明
```

## 环境要求

- Qt 6.10.0（含 Qt Bluetooth 模块）
- Android SDK / NDK（Qt Creator Android 套件），详细的安装方法，请查看我的博客：https://blog.csdn.net/liangyuna8787/article/details/166103006?spm=1001.2014.3001.5502
- 测试需两部 Android 手机（一部跑本 App，一部跑 nRF Connect）

## 使用步骤


## BLE 关键流程（代码对应）

```
startScan() ──权限检查──► DiscoveryAgent.start()
onDeviceFound()           收集广播（名字/UUID，去重）
connectToDevice()         QLowEnergyController::createCentral
onConnected()             discoverServices()
onServiceDiscovered()     createServiceObject + discoverDetails
onServiceStateChanged()   记录 Write 特征 + 向 CCCD(0x2902) 写 0100 订阅 Notify
onCharacteristicChanged() 收到推送 → logReceived
sendData()                writeCharacteristic 写可写特征
```

## BLE 核心知识点速查

| 概念 | 说明 |
|---|---|
| Central / Peripheral | 本 App 是 Central（扫描、发起连接）；对端是 Peripheral（广播） |
| 广播包 31 字节 | 广播内容超限会失败；广播仅用于被发现，不影响连接后通信 |
| GATT 层级 | Service → Characteristic → Descriptor |
| 特征属性 | Read / Write / WriteNoResponse / Notify / Indicate |
| CCCD (0x2902) | 写 `0100` 开 Notify，`0200` 开 Indicate；不写收不到推送 |
| MTU | 默认 23 字节（有效载荷 20 字节），长数据需分包 |

## 常见问题

| 问题 | 原因 / 解决 |
|---|---|
| 扫描不到设备 | 权限未授予；对方广播开关未开；只设了 UUID 没设名字且旧版代码过滤了无名设备 |
| 连接后收不到数据 | 特征没有 Notify 属性；未写 CCCD（看日志有无"已订阅特征"）；发送方没用 Notification 方式 |
| nRF 显示 CCCD disabled | 断开重连，让 App 重新订阅 |
| 连接后立刻断开 | 手机 BLE 缓存问题，两边重启蓝牙 |
| 广播配置报数据超标 | 名字+UUID 超 31 字节，分开放广播包/扫描响应包，或只留名字 |

## 修改目标硬件

连接真实 BLE 模块（如单片机自定义固件）时：
- 若需按 UUID 过滤/定向读写，在 `onServiceStateChanged()` 中对比
  `service->serviceUuid()` 与目标 UUID 即可
