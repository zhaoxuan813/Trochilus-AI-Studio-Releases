> ## 已停止维护（归档说明）
>
> 本仓库是 **Trochilus AI Studio 标准版**（无记忆）的旧公开发行仓库。
> 标准版**已停止维护**，功能已整合升级到 **Trochilus AI Studio Pro**（单一主干，含长期记忆）。
>
> 本项目现已**不再对外公开发布**：源码与发行包仅保存在作者的私有仓库中。
> 兼容性：新旧版本 identifier 均为 com.omniai.desktop，数据目录不变，
> 覆盖安装后书签、会话、登录态与记忆库全部保留。

---

# Trochilus AI Studio — 发行版下载

本仓库**只存放发行包（Releases），不包含任何源码**。源码不公开。

[Trochilus AI Studio](https://github.com/zhaoxuan813/Trochilus-AI-Studio-Releases/releases) 是一个多 WebView 的 AI 工作台
（Rust + Tauri 2）：快捷栏里每个 AI 站点各自跑在独立 WebView 面板里，数据目录隔离、可拖拽排序、可缩放。

## 版本线

| | Studio（本仓库发行） | Studio Pro |
|---|---|---|
| 长期记忆（L0/L1/L2） | 无 | 有（记忆面板、工作区、聊天召回） |
| 分发 | 公开下载 | 私有，不对外分发 |

本仓库只发布 **Studio（标准版）** 的安装包。Pro 版本不公开。

## 下载最新版

前往 [Releases](https://github.com/zhaoxuan813/Trochilus-AI-Studio-Releases/releases/latest)，按平台选择：

| 平台 | 文件 |
|---|---|
| Windows 安装版 | `Trochilus-AI-Studio_x.y.z_x64-setup.exe` |
| Windows 便携版 | `Trochilus-AI-Studio_x.y.z_x64-portable.exe` |
| macOS | `Trochilus-AI-Studio_x.y.z_universal.dmg`（Apple Silicon + Intel 通用） |

## 安装提示

- **Windows**：安装包使用自签名证书（`CN=Hummingbird Technologies`），出现「未知发布者」属正常，可继续安装；
  SmartScreen 提示选「仍要运行」。若报「安装程序无法创建或写入临时文件」，把安装包**复制到桌面/下载目录**再运行。
- **macOS**：首次打开如被 Gatekeeper 拦截，右键 → 打开，或执行：
  ```bash
  xattr -dr com.apple.quarantine "/Applications/Trochilus AI Studio.app"
  ```

## 主要功能

- 多面板工作台：控制栏 + 可编号面板（1–6），布局统一计算，面板可最大化/隐藏/缩放
- 面板隔离：远程站点按 host 独立 profile，登录态互不干扰
- 快捷栏：内置常用 AI 站点，右键重命名、拖拽排序、删除二次确认
- API 对话：多提供商管理、会话记录、Markdown 渲染、流式输出、消息虚拟化
- 链接外跳：AI 回复里的链接与网页里的 `target=_blank` 统一用系统默认浏览器打开
- 隐私开关：IPv6 泄露防护、地理定位关闭、最大面板数限制
