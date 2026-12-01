# 磁盘占用只读扫描报告

扫描时间：2026-12-01　|　方式：只读统计，未删除、未移动任何文件

## 一、总览

| 项目 | 数值 |
| --- | --- |
| 磁盘总容量 | 460 GiB |
| 系统卷已用 | 19 GiB |
| 数据卷已用 | 174 GiB（42%） |
| 可用空间 | 243 GiB |

**结论**：磁盘并不算满，还剩约 243 GiB。但确实存在大量历史缓存、临时目录和多份备份。

**重要提醒**：`du` 统计的是逻辑占用。APFS 的文件克隆（Chrome `code_sign_clone`）会共享底层数据块，被 `du` 重复计算，因此下面标注的 149 GiB 不等于删除后能实际释放 149 GiB。准确释放量需以清理后 `df` 为准。

## 二、占用大头（按逻辑大小）

| 逻辑占用 | 路径 | 性质 |
| --- | --- | --- |
| 149 GiB | `/private/var/folders/5v/6clv_vkx13bg6lctxl9dy8w80000gn/X/com.google.Chrome.code_sign_clone` | 203 份 `Google Chrome.app.bundle` 克隆，生成于 2026-11-25 ~ 11-30 |
| 70 GiB | `~/Documents/ChatGPT/历史项目恢复` | 用户数据备份（见下） |
| 21 GiB | `~/Library` | 应用数据 + 缓存 |
| 17 GiB | `~/KINGSWORKPLACE备份` | 用户数据备份 |
| 14 GiB | `/tmp/siyue-*` | 137 个临时条目，日期 2026-10-27 ~ 11-28 |
| 5.0 GiB | `~/Desktop` | 桌面文件 |
| 2.6 GiB | `~/.workbuddy` | 工作数据 |
| 2.3 GiB | `~/.ollama` | 本地模型 |

### 70 GiB 历史项目恢复的构成

- `Codex备份`：54 GiB
- `KINGSTORAGE项目`：10 GiB
- `思跃本机备份`：3.7 GiB
- `Restic备份`：1.6 GiB
- `_restic本地仓库`：959 MiB

### `~/Library` 的构成

- `Application Support`：8.4 GiB（其中 LarkShell 6.2 GiB）
- `Containers`：6.7 GiB（其中微信 4.9 GiB、企业微信 1.1 GiB）
- `Caches`：4.8 GiB

## 三、可优先评估的清理候选（目前均未处理）

| 项目 | 大小 | 说明 |
| --- | --- | --- |
| Chrome 签名克隆目录（203 份） | 149 GiB 逻辑 | 典型 Chrome 代码签名残留，建议先关闭 Chrome；实际释放量需验证 |
| `/tmp/siyue-*` 旧工作目录 | 约 8 GiB+ | 10~11 月的临时目录；最大目录 `siyue-reader-qa-1129` 约 5.8 GiB；`siyue-question-lomount`（约 801 MiB）是已挂载的 HFS 磁盘映像，不能直接删目录，需先卸载 |
| `~/Library/Caches/com.tencent.workbuddy.mac.BundleMigration` | 1.4 GiB | 含 463 MiB 安装包 `WorkBuddy-5.12.1...zip` |
| LarkShell 更新包 `update_downloading/*.zip` | 701 MiB | 更新下载缓存 |
| `~/Library/Caches/ms-playwright` | 449 MiB | 浏览器自动化依赖，若仍在做相关测试请保留 |
| `~/Library/Caches/pip` | 436 MiB | pip 下载缓存 |
| `~/.ollama/models` 中单个模型 blob | 2.5 GiB | 不再使用的本地模型可考虑删除 |

## 四、属于数据、需要你判断的部分

- `~/Documents/ChatGPT/历史项目恢复`（70 GiB）与 `~/KINGSWORKPLACE备份`（17 GiB）是备份数据，不建议直接删除。其中存在重复文件，例如 `openreader/.next/cache/webpack/.../0.pack`（323 MiB）出现 3 次，一段 406 MiB 的 `.mov` 出现 2 次。
- 微信 4.9 GiB、LarkShell 6.2 GiB 属于应用数据，更适合在对应应用内清理聊天记录/缓存。

## 五、下一步

本次扫描没有删除、移动或修改任何文件。如果要继续清理，需要你明确：

1. 是否关闭 Chrome 后清理那 203 份克隆目录；
2. `/tmp/siyue-*` 里哪些可以删（挂载的磁盘映像需单独卸载）；
3. 两份大备份是否保留、是否只去重。

确认后我会先列具体清单并备份路径，再逐项征求你的同意后执行。
