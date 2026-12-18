# 腕记

小米手环上能真正打字的记事本。

![腕记](media/cover.png)

## 能做什么

- **九宫格拼音**：收了 2 万个常用词，只按首字母也能打（J T 就是「今天」）
- **两套键盘**：默认全键盘（[喵喵输入法](https://github.com/NEORUAA/Vela_input_method)），也可以换成九宫格
- **会学习**：选过的词排在前面；上屏后给出联想词和常用标点，点一下就接着写（两套键盘都有）
- **好改**：点文字挪光标，撤销，停手后自动保存
- **好找**：搜索标题和正文，三种排序；实验功能里可以给记事分类
- **英文、数字、标点**，日期和时间一点就插入
- **导出**：二维码扫码带走；配合 AstroBox 插件「腕记同步」，能在手机上读取、复制、导出 Markdown，也能把手机上写好的文字发到手环
- **不联网**：记事只存在手环本机

## 适配

| 机型 | 屏幕 | 键盘 |
|---|---|---|
| 小米手环 9 | 192×490 胶囊屏 | 全键盘 / 九宫格 |
| 小米手环 10 / 10 NFC / 11 / 11 NFC | 212×520 胶囊屏 | 全键盘 / 九宫格 |
| 小米手环 9 Pro / 10 Pro | 336×480 矩形屏 | 全键盘 / 九宫格 |
| REDMI Watch 5 / 6 | 432×514 方屏 | 全键盘 / 九宫格 |
| Xiaomi Watch S5 | 圆屏 | 全键盘 / 九宫格 |

同一个安装包，按屏幕形状自动换一套尺寸。手环 11 在真机上验证过，其余机型在官方模拟器的对应屏幕上验证过；如果在你的手环或手表上有显示问题，欢迎提 issue。

## 安装

在 AstroBox 的资源商店里搜「腕记」，或者下载本仓库 `downloads/` 里的 `.rpk`，用 AstroBox 打开安装。

## 截图

| 全键盘 | 列表 | 九宫格 |
|---|---|---|
| ![](media/preview1.png) | ![](media/preview2.png) | ![](media/preview3.png) |

| 阅读 | 设置 | 记事菜单 |
|---|---|---|
| ![](media/preview4.png) | ![](media/preview5.png) | ![](media/preview6.png) |

| 搜索 |
|---|
| ![](media/preview9.png) |

## 许可

词库来自 [pinyinjs](https://github.com/sxei/pinyinjs)、[jieba](https://github.com/fxsjy/jieba)、[phrase-pinyin-data](https://github.com/mozillazg/phrase-pinyin-data)，全键盘用的是 NEORUAA 的 [Vela_input_method](https://github.com/NEORUAA/Vela_input_method)。均为 MIT 许可，许可全文在安装包的 `common/legal` 目录。

## 同一作者

同作者「腕账」：手环上几秒记一笔，3元买断
