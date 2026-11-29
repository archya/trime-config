# 同文输入法（TRIME）个人配置

> [!IMPORTANT]
> 这是个人自用配置的公开备份，**不是 TRIME 官方发布**，也不是小鹤音形的官方配置。
> 遇到问题请在本仓库提 issue，不要去上游仓库报。

本仓库包含两部分内容：一份同文输入法主题，一份基于小鹤音形的码表方案。

> **本仓库不包含词库**，原因见文末「关于词库」。方案的词库需要你自己准备。

## 目录

| 路径 | 内容 |
|---|---|
| `theme/custom.trime.yaml` | 同文输入法主题（键盘布局、配色、按键行为） |
| `schema/xiaohe_yinxing.schema.yaml` | 小鹤音形码表方案（26 键，最长 4 码，四码唯一自动上屏） |
| `schema/default.custom.yaml` | 指定启用上述方案 |

## 环境要求

- 同文输入法（TRIME）3.3.x。主题里用到了 `ascii:` / `ascii_swipe_*` 这类按状态覆盖键位的字段，**旧版本不支持**。
- Android 8.0 及以上。

## 安装

1. 把 `theme/custom.trime.yaml` 放进 TRIME 的用户目录：

   ```
   /sdcard/Android/data/<包名>/files/rime/custom.trime.yaml
   ```

   `<包名>` 视你装的版本而定，如 `com.osfans.trime` 或 `com.osfans.trime.debug`。

2. 把 `schema/` 下的两个文件放进同一目录。**另外还需要一份 `xiaohe_yinxing.dict.yaml` 词库**，否则方案无法编译。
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

## 关于词库

`xiaohe_yinxing.schema.yaml` 里声明了：

```yaml
translator:
  dictionary: xiaohe_yinxing
  prism: xiaohe_yinxing
```

也就是说它需要同目录下有一个 `xiaohe_yinxing.dict.yaml`。**这个文件本仓库不提供**，原因是：

小鹤音形的官方词库与原始配置文件版权所有，官方在最终用户许可协议中明确「只授予使用许可，而非出售」，并对反向工程、反编译、反汇编作出限制；社区里流传的整理版码表大多标注为 **BY-NC**（禁止商业使用）。码表属于受版权保护的数据库内容，**原样上传公开仓库属于再分发，存在版权风险**。

想用这个方案，有两条路：

1. **从官方或你已有的合法副本自行获取**。小鹤音形官网: <https://flypy.com>。把得到的词库命名为 `xiaohe_yinxing.dict.yaml`，`name` 字段保持 `xiaohe_yinxing`，放进 `rime/` 目录即可。
2. **自己整理码表**。Rime 词库格式很简单，每行 `字词<TAB>编码<TAB>权重`，文件头如下：

   ```yaml
   # Rime dictionary
   ---
   name: xiaohe_yinxing
   version: "1.0"
   sort: by_weight
   use_preset_vocabulary: false
   columns:
     - text
     - code
     - weight
   ...
   ```

   本方案按「单字＝双拼音码 2 码＋形码 2 码、词组取各字首码」取码，也支持 1～3 码简码，你在自己整理时按同样规则编码即可。

社区里的开源实现可参考：<https://github.com/amorphobia/openfly>（注意其整理词库标注为 BY-NC，代码为 MIT）。

## 版权与许可

- 本仓库以 **GPL-3.0-or-later** 发布，见 `LICENSE`。
- `theme/custom.trime.yaml` 源自 Rime 社区的同文输入法主题（文件头保留了 `SPDX-FileCopyrightText: 2015-2024 Rime community` 与 GPL 声明），并在此基础上修改，原作者标注为「风花絮」，键盘布局部分标注为「暖暖」。**这些署名均已保留，请勿删除。**
- `schema/xiaohe_yinxing.schema.yaml` 由本仓库作者编写（方案结构、取码规则与引擎配置），同样以 GPL-3.0-or-later 发布。
- 「小鹤音形」「小鹤双拼」是各自的商标与著作权作品，本仓库与官方无任何关联。

如果你要再分发本仓库或其中的文件，请一并保留上述署名与 `LICENSE`。
