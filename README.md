# defilade-build

Defilade 的 **EXE 远程更新仓库**。玩家端的 `DefiladeUpdater.exe` 从这里读清单、下更新包。

## 清单地址（update.json 挂在这里）

```
https://raw.githubusercontent.com/2089485250/defilade-build/main/update.json
```

`DefiladeUpdater.exe` 同目录的 `updater.json` 里 `manifest_url` 就填这个。

## 发版流程

1. 本机改 `project.godot` 的 `config/version`，导出 `Defilade.exe` + `Defilade.pck` 到 `E:\DefiladeWork\build\`。
2. 跑 `发布新版本.ps1 -Version 0.1.213` → 生成 `Defilade.pck.part01…08`（按 1.5 GB 切卷）、`update.json`、`version.json`。
3. 在本仓库建 Release（tag `v0.1.213`），把产物目录里的文件**全部**上传（单文件必须 < 2 GB，所以 pck 是分卷）。
4. 用新的 `update.json` 覆盖本仓库根目录这份。
5. 玩家双击 `DefiladeUpdater.exe` 即自动更新。

## 目录说明

| 路径 | 作用 |
|---|---|
| `update.json` | 远程版本清单：`version` / `notes` / `exe` / `pck.parts[]` |
| Release 资产 | `Defilade.exe`、`Defilade.pck.partNN` 等真实文件 |

清单里的下载地址按 `https://github.com/2089485250/defilade-build/releases/download/v<版本>/<文件名>` 拼。
