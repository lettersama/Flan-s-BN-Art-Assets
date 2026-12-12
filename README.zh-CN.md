[![English](.github/assets/english-inactive.svg)](README.md) [![简体中文 — 当前语言](.github/assets/chinese-active.svg)](README.zh-CN.md) [![日本語](.github/assets/japanese-inactive.svg)](README.ja.md) [![한국어](.github/assets/korean-inactive.svg)](README.ko.md) [![Русский](.github/assets/russian-inactive.svg)](README.ru.md)

# Flan's BN Art Assets

[![在线浏览](.github/assets/browse-zh.svg)](https://lettersama.github.io/Flan-s-BN-Art-Assets/?lang=zh)

这里收录了 **Flan's BN** 的游戏内像素美术，图鉴支持在线浏览和离线使用，提供简体中文、英语、日语、韩语和俄语五种语言。

共 **4,808 张 PNG**、**8 份 Aseprite 原稿**和 **5 份演出数据**。我们从 8 个游戏场景和运行时加载逻辑追踪引用，对照 Unity 打包报告排除了无关实验素材。文件名和整张图集都保留了原样。

![辉夜场景中映在水面上的月光](04%20Paper%20Theater/Events/Ev167_Kaguya/Ev167_void_moon_floor.png)

## 获取素材

### 方式一 · 下载 ZIP 压缩包

1. [下载完整素材包](https://github.com/lettersama/Flan-s-BN-Art-Assets/archive/refs/heads/main.zip)
2. 解压整个压缩包，保留 `index.html` 和 8 个编号文件夹的相对位置。

### 方式二 · 从 GitHub 克隆仓库

```sh
git clone https://github.com/lettersama/Flan-s-BN-Art-Assets.git
```

## 浏览像素图鉴

点击上方「在线浏览」即可打开图鉴。离线时，用浏览器打开解压后的 `index.html` 即可，无需安装 Unity。点击顶部的语言按钮切换语言，当前目录和筛选条件会保留。

- 按 <kbd>D</kbd> 打开**快捷目录**。试试输入 `Ev163`，可以直接找到这场演出的布景。
- 按 <kbd>/</kbd> 搜索卡牌、角色或文件名，五种语言都能搜。
- 点开图集可以逐格查看。按 <kbd>←</kbd> 或 <kbd>→</kbd> 切换文件，按 <kbd>Esc</kbd> 关闭预览。

## 快捷目录

| 快捷目录 | 文件数 |
| --- | ---: |
| [01 角色与立绘](01%20Characters/) | 224 |
| [02 卡牌](02%20Cards/) | 1124 |
| [03 主线与馆内场景](03%20Story%20and%20Mansion/) | 363 |
| [04 纸片剧场](04%20Paper%20Theater/) | 1916 |
| [05 插画与过场](05%20Illustrations%20and%20Cutscenes/) | 143 |
| [06 界面与图标](06%20UI%20and%20Icons/) | 391 |
| [07 战斗与特效](07%20Battle%20and%20Effects/) | 655 |
| [08 演出数据](08%20Sequence%20Data/) | 5 |

[资产清单](Asset-Manifest.csv) 列出了原始路径、尺寸和 SHA-256 校验值。[切片坐标](Sprite-Slices.csv) 记录了 697 个文件中的 7,405 个切片和动画帧。坐标以左上角为原点，单位为像素。

## 许可协议

[MIT](LICENSE)

东方 Project 及其角色的相关权利归上海爱丽丝幻乐团所有。第三方作品沿用各自的许可协议。
