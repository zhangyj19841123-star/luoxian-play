# Kitchen Table UI 游戏字体

本项目的中英文界面使用 Kitchen Table UI。这份字体由 Noto Sans SC 2.004-H2 派生，保留 Adobe 版权、商标、设计人员及作者信息，遵守 [SIL Open Font License 1.1](OFL.txt)。游戏及源码包随附的字体文件本身也在名称表第 13 项嵌入了完整许可文本。

> Copyright 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'

## 原始文件

使用 [Google Fonts 字体库中的 Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc)。下表的 SHA-256 用于复核本次使用的原始文件。上游可能更新，构建脚本会在原始文件内容变化后停止，便于重新核对来源和许可。

| 原始文件 | SHA-256 |
|---|---|
| [NotoSansSC[wght].ttf](https://github.com/google/fonts/blob/main/ofl/notosanssc/NotoSansSC%5Bwght%5D.ttf) | `a3041811a78c361b1de50f953c805e0244951c21c5bd412f7232ef0d899af0da` |
| [OFL.txt](https://github.com/google/fonts/blob/main/ofl/notosanssc/OFL.txt) | `1c05c68c34f9708415aada51f17e1b0092d2cea709bf4a94cd38114f9e73d7d9` |

## 修改与复验

[生成脚本](../scripts/subset-font.py) 从游戏源码提取界面用字，补入可打印 ASCII、常用中英标点和用于检查密集笔画的「母」字。脚本移除未使用的字形、提示及竖排信息，固定字重为 750，并将字体族改名为 Kitchen Table UI。PostScript 名称为 KitchenTableUI-Bold。衍生字体继续使用 SIL OFL 1.1。许可全文及原作者信息应随字体保留。

本次修改还包括字形轮廓。脚本先合并原字形中互相覆盖的笔画，再按线段长度、相邻切线和转角计算圆角大小，用二次贝塞尔曲线连接笔画端头与转角。内角使用较小的半径，为「露」「餐」等字留出空隙。各字形沿用原有的水平前进宽度。

本次随附的 `KitchenTableUI.ttf` 覆盖 542 个字符，文件大小为 295688 字节，SHA-256 为 `05a02df2f2d4fcdc6db3d61eb57ae2f0aa597337290f8089d68a6c00e9511739`。更改用字范围后，文件摘要也会变化。

更改游戏文字后，在项目根目录用 Python 3、FontTools 4.59.2 和 Node.js 运行以下命令。合并笔画时使用 `@napi-rs/canvas` 0.1.100，Node.js 应能从本地模块目录或 `NODE_PATH` 加载它。生成与复现需要原始字体 `build/fonts/NotoSansSC.ttf`。游戏运行时无需这些构建工具或原始大字库，也不会联网获取字形。

第一条命令生成字体。`--check` 可单独运行，只需要 Python 和 FontTools，用于检查随包字体的字符覆盖、非空轮廓、字重、名称和许可。`--reproduce` 在内存中重新构建并逐字节比对，同时复查每个可见字符的轮廓数量，便于发现像「整」右上角这样容易被填实的留白。该检查不会覆盖现有字体。

```sh
PYTHONPATH=build/font-tools /usr/bin/python3 scripts/subset-font.py
PYTHONPATH=build/font-tools /usr/bin/python3 scripts/subset-font.py --check
PYTHONPATH=build/font-tools /usr/bin/python3 scripts/subset-font.py --reproduce
shasum -a 256 fonts/KitchenTableUI.ttf
```

生成后需重新构建内联游戏和各平台发行文件。以上记录对应字体文件及其修改，不涉及游戏名称、图形或其他素材的商标与版权审核。
