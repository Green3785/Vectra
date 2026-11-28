# Vectra Agent for Unraid

Vectra Agent 是 Vectra App 的 Unraid 服务端插件，提供服务器管理接口与插件内 Web 控制台。

本仓库用于分发插件安装包、版本说明和校验文件，不包含应用源码。当前版本为 **[v0.1.0-beta.1](https://github.com/Green3785/Vectra/releases/tag/v0.1.0-beta.1)**，属于公开测试版本，不是稳定发行版。

## 安装

目标平台为 Linux x86_64；本次最低 Unraid 版本为 **7.1.4**，实际平台验证仅覆盖 7.1.4。

新安装时，在 Unraid 的 **Plugins → Install Plugin** 中填写：

```text
https://raw.githubusercontent.com/Green3785/Vectra/main/vectra-agent.plg
```

安装后从 Plugins 打开 **Vectra Agent**，按页面完成初始化。Web 控制台使用 Unraid 登录会话；手机 App 仍直接连接 Agent，需要单独核对地址及证书信任。插件不会修改系统 Nginx/PHP-FPM 配置。需要许可证的功能仍受许可证状态约束。

版本专用 PLG、TXZ、manifest 和 `SHA256SUMS` 位于对应 [Release](https://github.com/Green3785/Vectra/releases/tag/v0.1.0-beta.1)。下载后可用 `shasum -a 256 -c SHA256SUMS` 验证这三个文件。安装描述文件也绑定了 TXZ 的 SHA-256。

## 本次变化

- 从内部 `0.1.0-preview.20261128.1` 基准转入 `0.1.0-beta.1` 版本体系。
- 插件内 WebGUI 通过同源 PHP 与本机私有 Unix socket 管理 Agent，复核管理员会话、Origin 和 CSRF；管理密钥留在服务端。
- 保留 App 直连、现有首装/证书流程，以及中英文、主题、窄窗口和配对令牌遮挡行为。

## 已知限制

- 基准包的一次升级出现 `rollback_manual_attention`，经人工核验恢复。原始故障原因尚未确认，自动升级/回滚和真实冷启动仍需进一步验证；本 beta 不构成这些流程已通过的声明。
- Unraid 自身按字符串比较插件版本。旧日期型 Preview 到 beta 不会作为常规自动更新提供；既有内部实例需要单独的迁移计划。协调器只接受已确认摘要的 `0.1.0-preview.20261128.1` 基准迁移，其他旧包不自动放行。
- 不宣称所有 Unraid 6.12/7.x 版本兼容；其他平台版本、完整 App 真机及订阅组合未由本次发布重新验收。

版本阶段和后续递增规则见 [VERSIONING.md](VERSIONING.md)。第三方依赖许可材料随安装包提供，安装后位于插件的 `licenses/` 目录。

---

This repository distributes Vectra Agent plugin packages only. **v0.1.0-beta.1 is a pre-release**, tested on Unraid 7.1.4. Application source code is not included. The internal date-based preview requires a separate migration procedure; automatic upgrade/rollback and cold-boot recovery are not fully validated.
