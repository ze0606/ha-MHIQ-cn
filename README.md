# 三菱重工海尔 智能空调 集成（中文镜像）

> 本仓库是 **[`C3H3-AI/ha-MHIQ`](https://github.com/C3H3-AI/ha-MHIQ)** 的镜像，
> **代码逐字节未做任何修改**。原始项目、作者与版权归属见下方「来源与许可」。

## 来源与许可

| 项 | 值 |
|---|---|
| 镜像来源 | https://github.com/C3H3-AI/ha-MHIQ |
| 作者 | [C3H3-AI](https://github.com/C3H3-AI) |
| 许可证 | MIT（见 `LICENSE`） |
| 集成域名 | `slac` |
| 界面名称 | 三菱智能空调 |
| manifest 版本 | `1.4.0` |
| 源码快照 | 分支 `main`，对应上游 1.4.0（2026-12-05） |
| 最低 HA 版本 | `2024.12.0` |

上游仓库的原始 README 保存在 [`README.upstream.md`](README.upstream.md)，未做改动。

> 唯一的非代码性差异：上游的 `.github/` 目录（CI 工作流与 issue 模板）未包含在本镜像中 —— 那是上游仓库自身的自动化配置，不是集成的一部分。集成源码 `custom_components/slac/` 保持逐字节不变。

## 这个集成适配什么设备

**三菱重工海尔** 智能空调，通过官方 **SC-MIAS-W3M** WiFi 模块接入，配套手机 App 为 **「三菱智能空调」（SLAC）**。

- 一个 WiFi 模块可管理多台室内机（含地暖模块，具体数量取决于设备配置）
- 登录方式：**中国大陆手机号 + 密码**

## 功能

- **空调（climate）**：每台室内机一个实体，支持开关、目标温度、模式（制冷/制热/除湿/送风/自动）、风速、摆叶
- **地暖模块**：同样作为 climate 实体（addr=0）
- **预设模式**：自清洁 / 热除菌 / 舒适风
- **独立开关**：新风、辅热
- **传感器**：故障码、控制模式（本地/远程）、设备型号；可选天气服务（室外温度、空气质量）
- **二进制传感器**：WiFi 模块在线状态、设备在线状态、水泵运行状态
- **按钮**：`button.slac_force_sync` 立即同步（重建会话 + 重连长连接 + 刷新一次）、`button.slac_speaker_code` 获取音箱配对码
- **Token 自动刷新**，无需手动处理过期

## 通信方式说明

这是一个 **云端推送** 集成（`iot_class: cloud_push`）：

- 控制与状态经厂商云接口 `slacapp2.mhaq.cn`（阿里云 IoT）完成
- 长连接使用 MQTT 推送属性、上下线与事件
- **状态刷新**：轮询 10 秒；长连接建立后降为 60 秒兜底
- 面板或遥控器上的改动有时不会立即上报到云端 —— 此时可点「立即同步」按钮，或查看空调实体属性中的 `last_cloud_report` / `cloud_report_age_seconds` 判断云端快照有多旧

> 依赖 `paho-mqtt>=1.6.1`。Home Assistant 官方镜像通常已内置。

## 安装

### 方式一：HACS（推荐）

1. HACS → 集成 → 右上角菜单 → 自定义存储库
2. 添加 `https://github.com/ze0606/ha-MHIQ-cn`
3. 类别选「集成」，搜索 **三菱智能空调**，下载
4. 重启 Home Assistant

### 方式二：手动

把 `custom_components/slac/` 整个目录复制到 HA 配置目录的 `custom_components/` 下：

```
/config/custom_components/slac/
```

然后重启 Home Assistant。

## 配置

1. 设置 → 设备与服务 → 添加集成 → 搜索 **三菱智能空调** 或 **SLAC**
2. 填入**中国大陆手机号**与**三菱智能空调 App 密码**
3. 天气服务可选，开启时填写所在地区
4. 提交完成，设备会自动发现

> 密码仅存储在本地 Home Assistant，不会发送到任何第三方服务器。

## 版本说明

上游 `main` 分支的 manifest 版本为 `1.4.0`，而上游**最新 release tag 是 `v1.3.3`**（2026-11-27）。本镜像跟随 `main`（1.4.0），相比 v1.3.3 多了：

- 空调实体的 `last_cloud_report` / `cloud_report_age_seconds` 属性（判断云端快照新鲜度）
- 「立即同步」按钮（`button.slac_force_sync`）

如果需要更保守的版本，请改用上游的 `v1.3.3` release。

## 免责声明

- 本仓库**不是**上游作者的官方发布渠道，问题反馈请向上游提交：https://github.com/C3H3-AI/ha-MHIQ/issues
- 代码原样保留 MIT 许可与原作者署名
- 本集成与三菱重工海尔及其子公司无任何关联、授权或官方支持
- 三菱重工海尔及相关商标归其各自所有者所有

## 相关

- `https://github.com/ze0606/ha-daikin-d611-cn` —— 大金 DTA117D611（I-P BOX）网关集成
- `https://github.com/ze0606/ha-dsair2-cn` —— 大金 DS-AIR / 金制空气集成
- `https://github.com/ze0606/ha-deye-dehumidifier-cn` —— 德业除湿机集成
