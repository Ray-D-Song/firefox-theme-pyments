# Pyments Firefox Theme

基于你提供的 Neovim `pyments` 调色板，做了一个偏 Pygments Default Style 风格的 Firefox 浅色主题。

## 配色思路

- 浏览器整体基底使用 `bg` / `bg_alt`：保持 Pygments 默认的浅底观感。
- 标签和工具栏主文字使用 `fg`：沿用变量色 `#19177C` 作为主题识别色。
- 选中态和输入框高亮使用 `selection`：保留 `#d0d0ff` 这类轻蓝选区。
- 焦点边框和活动标签线使用 `blue`：用 `#0000FF` 强化当前上下文。
- 关注态图标使用 `red`，加载态使用 `magenta`：借用字符串色和装饰器色做功能性强调。

## 文件

- `manifest.json`：Firefox 静态主题定义

## 本地加载

1. 打开 `about:debugging#/runtime/this-firefox`
2. 点击“临时载入附加组件”
3. 选择这个目录下的 `manifest.json`

## 说明

- 这是一个适合快速预览和继续微调的最小可用版本。
- 如果你后面想继续贴近 Neovim 主题，我建议下一步重点微调 `frame`、`toolbar`、`icons`、`tab_selected` 这 4 组颜色，因为它们最影响第一眼观感。
