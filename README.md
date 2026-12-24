# 同文输入法（TRIME）个人配置

> [!IMPORTANT]
> 这是个人自用配置的公开备份，**不是 TRIME 官方发布**，也不是小鹤音形的官方配置。
> 遇到问题请在本仓库提 issue，不要去上游仓库报。

本仓库包含三部分内容：一份同文输入法主题、一份基于小鹤音形的码表方案，以及配套码表。

## 目录

| 路径 | 内容 |
|---|---|
| `theme/custom.trime.yaml` | 同文输入法主题（键盘布局、配色、按键行为）；`voice` 分支中该主题名称改为「语音录入」 |
| `schema/xiaohe_yinxing.schema.yaml` | 小鹤音形码表方案（26 键，最长 4 码，四码唯一自动上屏） |
| `schema/default.custom.yaml` | 指定启用上述方案 |
| `dict/xiaohe_yinxing.dict.yaml` | 配套码表，68,376 行（详见「关于码表」） |

## 环境要求

- 同文输入法（TRIME）3.3.x。主题里用到了 `ascii:` / `ascii_swipe_*` 这类按状态覆盖键位的字段，**旧版本不支持**。
- Android 8.0 及以上。

## 安装

1. 把 `theme/custom.trime.yaml` 放进 TRIME 的用户目录：

   ```
   /sdcard/Android/data/<包名>/files/rime/custom.trime.yaml
   ```

   `<包名>` 视你装的版本而定，如 `com.osfans.trime` 或 `com.osfans.trime.debug`。

2. 把 `schema/` 下的两个文件、以及 `dict/xiaohe_yinxing.dict.yaml` 放进同一目录。缺了码表，方案无法编译。
3. 在 TRIME 设置里执行「部署」，或在输入法界面点「部署」按钮。
4. 部署完成后在「方案」里会看到「小鹤音形」；主题在「主题」里选「自定义」。

## 主题包含的改动

这份主题是在他人作品基础上改的（见「版权与许可」），主要改动：

- **空格键分段操作**：点击上屏空格；左滑光标左移、上划撤销；右滑光标右移（中文态）或上屏空格（英文态），上划重做。
- **英文态独立键位**：用 `ascii:`、`ascii_swipe_left/right/up`、`ascii_label_symbol` 给同一个键在英文态绑定不同的动作与标签，解决切换中英后键位不跟随的问题。
- **底部固定栏等宽铺满**，文字标签随键宽缩放。
- **撤销/重做按键**：`undo_commit`、`redo_commit`（需要输入法端支持这两个命令，配套的输入法分支见 <https://github.com/archya/trime/tree/personal>）。
- 中文态标点按半角宽度输入，配合输入法端的 `ascii_punct` 校准。

> 如果你用的是官方版 TRIME，`undo_commit` / `redo_commit` 这两个命令可能不存在，对应按键会没有反应，其余功能不受影响。

## 关于码表

`xiaohe_yinxing.schema.yaml` 里声明了：

```yaml
translator:
  dictionary: xiaohe_yinxing
  prism: xiaohe_yinxing
```

配套码表是 `dict/xiaohe_yinxing.dict.yaml`，直接用即可。

**来源说明（重要）**：这份码表的**编码与词条源自小鹤音形原版百度搜狗挂载词库**，再按小鹤音形规则**逐条整理**（原始格式是「编码<TAB>词语」，已转成 Rime 的「词语<TAB>编码<TAB>权重」）。

也就是说：**它不是从小鹤音形官方词库反向导出的，也没有使用官方的原始配置文件。** 编码规则（双拼键位、形码取码顺序）属于公开的输入法原理，具体到每个词的编码是依规则整理出的结果。

规模：

| 项 | 数值 |
|---|---|
| 总行数 | 68,376 |
| 唯一词 | 61,752 |
| 唯一编码 | 64,002 |
| 文件大小 | 约 1.11 MB |
| 权重 | 9～19（按常用度分层，非字频统计） |

码表覆盖单字、常用词组与成语谚语，最长条目 11 字（如「压死骆驼的最后一根稻草」）。一字多码（多音、多形）是正常现象，例如同一个字可能同时有音码与简码。

**如果你想换成自己的码表**：把文件命名成 `xiaohe_yinxing.dict.yaml`、`name` 字段保持 `xiaohe_yinxing` 放进 `rime/` 目录，重新部署即可。Rime 词库格式很朴素，每行 `词语<TAB>编码<TAB>权重`，文件头如下：

```yaml
# Rime dictionary
---
name: xiaohe_yinxing
version: "1.0"
sort: by_weight
...
```

社区里另有开源实现可参考：<https://github.com/amorphobia/openfly>（其整理词库标注 BY-NC，程序代码为 MIT）。

## 版权与许可

- `theme/` 与 `schema/` 以 **GPL-3.0-or-later** 发布，见 `LICENSE`。
- `dict/xiaohe_yinxing.dict.yaml` 以 **CC BY 4.0** 发布：可自由使用、修改、再分发，保留文件头的来源说明即可。
- `theme/custom.trime.yaml` 源自 Rime 社区的同文输入法主题（文件头保留了 `SPDX-FileCopyrightText: 2015-2024 Rime community` 与 GPL 声明），并在此基础上修改，原作者标注为「风花絮」，键盘布局部分标注为「暖暖」。**这些署名均已保留，请勿删除。**
- `schema/xiaohe_yinxing.schema.yaml` 与 `dict/` 下的码表由本仓库作者整理。
- 「小鹤音形」「小鹤双拼」是各自的商标与著作权作品，本仓库与官方无任何关联；如果你需要官方词库，请自行前往 <https://flypy.com> 获取。

如果你要再分发本仓库或其中的文件，请一并保留上述署名、`LICENSE` 与码表头部的来源说明。
