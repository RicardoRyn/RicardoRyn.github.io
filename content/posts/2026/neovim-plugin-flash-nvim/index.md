---
title: "Neovim 插件 —— folke/flash.nvim"
date: 2026-12-03T18:18:38+08:00
lastmod: 2026-12-29T09:54:37+08:00
draft: false
description:
toc: true
tocOpen: false
tags: []
math: false
---

## 介绍

在 Neovim 中，我们每天都在进行大量的光标移动操作。
无论是使用 `h/j/k/l` 上下左右移动，还是通过 `w/e/b/f/t` 等 Vim 原生 motion 定位光标，这些操作都已经足够高效。
但当我们需要跳转到屏幕中距离较远的位置，或者在一段代码中快速定位某个特定位置时，传统的移动方式多少还是显得有些繁琐。

这时候，[flash.nvim](https://github.com/folke/flash.nvim) 就能派上用场了。

flash.nvim 是由 [folke](https://github.com/folke) 开发的一款 Neovim 插件，它的核心思想非常简单：**为每个搜索结果分配一个简短的标签，按下对应的标签就能跳到目标位置。**

这篇博客不会介绍 flash.nvim 的全部功能（因为我用到的功能可能不足百分之一），而是准备介绍我是如何使用它的。

## 配置

在 vim.pack 中安装：

```lua
-- lua/config/pack.lua

{ src = "https://github.com/folke/flash.nvim" },
```

我的配置：

<details>
<summary> 展开看全部 </summary>

```lua
local function _format_labels(opts)
  if opts.match.label2 then
    return {
      { opts.match.label1, "FlashLabel" },
      { opts.match.label2, "FlashMatch" },
    }
  else
    return {
      { opts.match.label1, "FlashLabel" },
    }
  end
end

local function _filter_folded_matches(matches)
  for i = #matches, 1, -1 do
    local line = matches[i].pos[1]
    local fold_start = vim.fn.foldclosed(line)
    if fold_start ~= -1 and fold_start ~= line then
      table.remove(matches, i)
    end
  end
end

local function _second_phase_jump(match, state, format_fn, label_opts)
  label_opts = label_opts or {}
  local Flash = require("flash")
  state:hide()
  Flash.jump({
    search = { max_length = 0 },
    highlight = { matches = false },
    label = vim.tbl_deep_extend("force", { format = format_fn }, label_opts),
    matcher = function(win)
      return vim.tbl_filter(function(m)
        return m.label1 == match.label1 and m.win == win
      end, state.results)
    end,
    labeler = function(matches)
      for _, m in ipairs(matches) do
        m.label1 = m.label2
        m.label2 = nil
        m.label = m.label1
      end
    end,
  })
end

local function jump_to_a_line(direction)
  direction = direction or "up"
  local Flash = require("flash")

  -- calc the viable lines
  local top = vim.fn.line("w0")
  local bottom = vim.fn.line("w$")
  local visible = bottom - top

  -- calc the head char
  local h = visible <= 26 and 0 or math.min(26, math.ceil((visible - 26) / 25))

  Flash.jump({
    search = { mode = "search", max_length = 0, multi_window = false },
    label = { after = { 0, 0 }, uppercase = false, format = _format_labels },
    pattern = "^",
    action = function(match, state)
      if match.label2 then
        _second_phase_jump(match, state, _format_labels, { after = { 0, -1 } })
      else
        state:hide()
        vim.api.nvim_win_set_cursor(match.win, { match.pos[1], match.pos[2] })
      end
    end,
    labeler = function(matches, state)
      _filter_folded_matches(matches)

      local labels = state:labels()
      local n = #matches
      local cursor_line = vim.fn.line(".")

      -- Build ordered indices: priority direction first (closest to cursor), then the rest
      local ordered = {}
      local primary = {} -- lines in the target direction
      local secondary = {} -- lines in the opposite direction

      if direction == "up" then
        for i = 1, n do
          if matches[i].pos[1] <= cursor_line then
            table.insert(primary, i)
          else
            table.insert(secondary, i)
          end
        end
        -- Reverse primary: closest to cursor first (matches are sorted ascending by line)
        for i = #primary, 1, -1 do
          table.insert(ordered, primary[i])
        end
        -- Secondary: below cursor, already in ascending order
        for _, idx in ipairs(secondary) do
          table.insert(ordered, idx)
        end
      else -- "down"
        for i = 1, n do
          if matches[i].pos[1] >= cursor_line then
            table.insert(primary, i)
          else
            table.insert(secondary, i)
          end
        end
        -- Primary: below cursor, already ascending (closest to cursor first)
        for _, idx in ipairs(primary) do
          table.insert(ordered, idx)
        end
        -- Reverse secondary: closest to cursor first (above cursor lines)
        for i = #secondary, 1, -1 do
          table.insert(ordered, secondary[i])
        end
      end

      -- Assign single-char labels to priority matches first
      local single_count = math.min(26 - h, n)
      for i = 1, single_count do
        local mi = ordered[i]
        matches[mi].label1 = labels[i]
        matches[mi].label2 = nil
        matches[mi].label = labels[i]
      end

      -- Assign double-char labels to remaining matches
      local idx = single_count + 1
      for header_i = 26 - h + 1, 26 do
        local header = labels[header_i]
        for second_i = 1, 26 do
          if idx > n then
            break
          end
          local mi = ordered[idx]
          matches[mi].label1 = header
          matches[mi].label2 = labels[second_i]
          matches[mi].label = header
          idx = idx + 1
        end
      end
    end,
  })
end

local function two_char_jump(opts)
  opts = opts or {}
  local target = opts.target or "start" -- "start" or "end"
  local Flash = require("flash")

  -- Patterns for word boundaries
  -- Beginnings: match the first char of each word segment, plus end of line
  -- Handles: start of line, after whitespace, after non-word chars, after underscore (snake_case), camelCase transitions
  local beginnings_pattern = [[\v((^|\s|\W)\zs\w|_\zs\w|\l\zs\u|$)]]
  -- Endings: match the last char of each word segment, plus end of line
  local endings_pattern = [[\v(\w\ze(\W|_)|\l\ze\u|$)]]
  local pattern = target == "end" and endings_pattern or beginnings_pattern

  Flash.jump({
    search = { mode = "search", multi_window = false },
    label = { after = false, before = { 0, 0 }, uppercase = false, format = _format_labels },
    pattern = pattern,
    action = function(match, state)
      _second_phase_jump(match, state, _format_labels)
    end,
    labeler = function(matches, state)
      _filter_folded_matches(matches)
      local labels = state:labels()
      for m, match in ipairs(matches) do
        match.label1 = labels[math.floor((m - 1) / #labels) + 1]
        match.label2 = labels[(m - 1) % #labels + 1]
        match.label = match.label1
      end
    end,
  })
end

require("utils.lazy").register({
  setup = function()
    vim.api.nvim_set_hl(0, "FlashLabel", { fg = "#ff007c", bold = true })
    vim.api.nvim_set_hl(0, "FlashMatch", { fg = "#7287fd" })
    require("flash").setup({
      labels = "asdghklqwertyuiopzxcvbnmfj",
      prompt = {
        prefix = { { " FlashSearch: ", "FlashPromptIcon" } },
      },
      search = {
        -- mode = "fuzzy"
      },
      jump = {
        pos = "end",
      },
    })
  end,
  -- stylua: ignore
  keys = {
    { { "n", "x", "o" }, "xx", function() require("flash").jump() end, { desc = "Flash" } },
    { { "n", "x", "o" }, "X", function() require("flash").treesitter() end, { desc = "Flash Treesitter" } },
    { "o", "r", function() require("flash").remote() end, { desc = "Remote Flash" } },
    { { "o", "x" }, "R", function() require("flash").treesitter_search() end, { desc = "Treesitter Search" } },
    { { "c" }, "<c-s>", function() require("flash").toggle() end, { desc = "Toggle Flash Search" } },
    { { "n", "v" }, "xh", function () two_char_jump({ target = "start" }) end, { desc = "Jump to word start" } },
    { { "n", "v" }, "xl", function () two_char_jump({ target = "end" }) end, { desc = "Jump to word end" } },
    { { "n", "v" }, "xj", function() jump_to_a_line("down") end, { desc = "Go to line below" } },
    { { "n", "v" }, "xk", function() jump_to_a_line("up") end, { desc = "Go to line above" } },
    { { "n", "v" }, "xw", function() require("flash").jump({ pattern = vim.fn.expand("<cword>") }) end, { desc = "Words" } },
    { { "n", "v" }, "xr", function() require("flash").jump({ continue = true }) end, { desc = "Resume" } },
  },
})
```

</details>

配置之所以这么长，是因为我自定义了一些辅助函数，让 flash 用起来更顺手。

因此先跳过开头定义的各种功能函数，直接看最下面的快捷键设置：

```lua
  keys = {
    { { "n", "x", "o" }, "xx", function() require("flash").jump() end, { desc = "Flash" } },
    { { "n", "x", "o" }, "X", function() require("flash").treesitter() end, { desc = "Flash Treesitter" } },
    { "o", "r", function() require("flash").remote() end, { desc = "Remote Flash" } },
    { { "o", "x" }, "R", function() require("flash").treesitter_search() end, { desc = "Treesitter Search" } },
    { { "c" }, "<c-s>", function() require("flash").toggle() end, { desc = "Toggle Flash Search" } },
    { { "n", "v" }, "xh", function () two_char_jump({ target = "start" }) end, { desc = "Jump to word start" } },
    { { "n", "v" }, "xl", function () two_char_jump({ target = "end" }) end, { desc = "Jump to word end" } },
    { { "n", "v" }, "xj", function() jump_to_a_line("down") end, { desc = "Go to line below" } },
    { { "n", "v" }, "xk", function() jump_to_a_line("up") end, { desc = "Go to line above" } },
    { { "n", "v" }, "xw", function() require("flash").jump({ pattern = vim.fn.expand("<cword>") }) end, { desc = "Words" } },
    { { "n", "v" }, "xr", function() require("flash").jump({ continue = true }) end, { desc = "Resume" } },
  },
```

这些快捷键就是我使用 flash 的全部入口。
flash 功能很多，但我实际在用的就这么几个。
不过它足够好用，已经覆盖了我编辑时的绝大部分场景。

## 输入，然后跳转

先看 flash 最核心的 jump 模式。以将触发键映射为 `xx` 为例：

```lua
{ { "n", "x", "o" }, "xx", function() require("flash").jump() end, { desc = "Flash" } },
```

按下 `xx` 后，屏幕会先“暗”下来：除搜索匹配之外的文本变灰，命令行出现 `FlashSearch:` 提示，等待你输入想找的字符。
这时只需要输入目标位置包含的字符，flash 就会在当前可见区域内搜索所有匹配项，并为每一个匹配结果分配一个对应的字母标签。
匹配到的字符保持高亮，其余文本仍然灰着，目标位置旁边则会出现醒目的标签。

接下来，按下目标位置对应的标签，光标就会瞬间跳过去。

<video controls playsinline style="max-width:100%">
    <source src="video/mp4/demo1.mp4" type="video/mp4">
    你的浏览器不支持视频播放。
</video>

比如，在上面的视频中，光标停在第 150 行，我想跳到第 168 行的 `match` 这个词上。
输入 `match` 后，flash 会在当前窗口里找出所有匹配的 `match`，并给每个匹配项分配一个标签；只要按下目标 `match` 旁边对应的 `w`，光标就直接跳过去了。

## 跳转到指定行

有时候，我们只想跳转到指定行，不需要定位到具体的单词。这时可以按下 `xj` 或 `xk`：

```lua
{ { "n", "v" }, "xj", function() jump_to_a_line("down") end, { desc = "Go to line below" } },
{ { "n", "v" }, "xk", function() jump_to_a_line("up") end, { desc = "Go to line above" } },
```

<video controls playsinline style="max-width:100%">
    <source src="video/mp4/demo2.mp4" type="video/mp4">
    你的浏览器不支持视频播放。
</video>

比如，在上面的视频中，光标停在第 150 行，我想跳到第 177 行。输入 `xj` 后，flash 会给每一行分配一个标签（一个或两个小写字母）；按下对应标签，就能跳到目标行。
这个功能在可视模式下同样可用，复制或删除指定段落的效率会高很多。

flash.nvim 其实在 README 中提供了 `Jump to a line` 的示例代码，但有一个问题：它的跳转标签可能会被分配为**单个大写字符**。
我个人觉得大写字符不好按，远不如**两个小写字符**顺手，所以专门写了 `jump_to_a_line` 和 `two_char_jump` 函数来实现这一功能。

它会按 `asdghklqwertyuiopzxcvbnmfj` 的顺序优先分配单字符标签；
可跳转的行较多时，就改用双字符标签，首字母通常是 `f` 或 `j` —— 这两个键正好位于左右手食指最舒适的位置。

> 这一习惯传承自 [hop.nvim](https://github.com/smoka7/hop.nvim)，
> 可惜它不能实现“先输入、再精准跳转”。
> 这一局，是 flash 胜了。:)

## 全屏单词跳转

用 `xx` 跳转时，需要先输入想找的字符。
但有时候，眼睛已经找到了目标单词，脑子还没反应过来它是怎么拼的。这时就可以按下 `xh` 或 `xl`：

```lua
{ { "n", "v" }, "xh", function () two_char_jump({ target = "start" }) end, { desc = "Jump to word start" } },
{ { "n", "v" }, "xl", function () two_char_jump({ target = "end" }) end, { desc = "Jump to word end" } },
```

`xh` 跳到词首，`xl` 跳到词尾。两者都能识别 `snake_case` 和 `camelCase` 中的单词，也会给每行的行尾打上标签。
比如，按下 `xl` 后，`twoCharJump` 中的 `o`、`r`、`p` 就会分别得到一个标签。

<video controls playsinline style="max-width:100%">
    <source src="video/mp4/demo3.mp4" type="video/mp4">
    你的浏览器不支持视频播放。
</video>

比如，在上面的视频中，光标停在第 150 行，我想跳到第 177 行的 `register` 这个词的末尾。
按下 `xl` 后，当前窗口里每个单词的末尾都贴上了由两个小写字母组成的标签；按下对应标签即可完成跳转。

换成 `xh`，标签就会出现在每个单词的第一个字符上。还是以 `twoCharJump` 为例，这次标记的就是 `t`、`C`、`J`。

<video controls playsinline style="max-width:100%">
    <source src="video/mp4/demo4.mp4" type="video/mp4">
    你的浏览器不支持视频播放。
</video>

## 兼容拼音

代码和注释里难免会有中文。
用原版 flash 搜中文时，我得先切换输入法，输入汉字，再按标签跳转。写代码时来回切换输入法，很容易打断思路。

于是我写了个小模块 [`utils.flash_nvim`](https://github.com/RicardoRyn/nvim/blob/main/lua/utils/flash_nvim/init.lua)，给 `xx` 加上拼音匹配：输入 `nihao`，能匹配到“你好”，然后照常按标签跳转。

用法和原来几乎一样，只是把 `xx` 的入口换成自己的函数：

```lua
{ { "n", "x", "o" }, "xx", function() require("utils.flash_nvim").jump() end, { desc = "Flash" } },
```

`require("utils.flash_nvim").jump()` 只是 flash 的一层薄封装：提示符、高亮、搜索范围和操作符模式都沿用 flash 原来的逻辑，我只换掉了匹配和分配标签这两步（`matcher` 和 `labeler`）。

匹配上有几个细节：

- 通过全拼匹配：例如 `nihao` 能找到“你好”。
- 输入到一半就可以匹配：比如输入 `niha` 时，“你好”已经高亮了，但 `o` 不会被分配成标签，你可以继续把拼音打完后再按标签，也可以直接按别的标签跳走。
- ASCII 字符、直接输入的中文以及文中已有的拼音仍然按字面匹配，原来的用法完全不受影响。
- 中文标点可以用对应的半角符号搜到，比如 `,` 对应 `，`、`.` 对应 `。`、`"` 对应 `“”`。

<video controls playsinline style="max-width:100%">
    <source src="video/mp4/demo5.mp4" type="video/mp4">
    你的浏览器不支持视频播放。
</video>

比如，在上面的视频中，光标停在第 1 行，我想跳到第 17 行的“配置”两个字上。
按下 `xx` 后输入 `peizhi`，屏幕上所有“配置”都被贴上了标签；接着按下目标位置对应的标签，光标就直接跳过去了。

汉字表来自 [rime-ice](https://github.com/iDvel/rime-ice)，由 [flash-any-pinyin.nvim](https://github.com/dirichy/flash-any-pinyin.nvim) 整理成 `pinyin.tsv`，覆盖四万多个汉字和常用中文标点；这个模块的灵感也来自 [flash-any.nvim](https://github.com/dirichy/flash-any.nvim) 和 flash-any-pinyin.nvim。

## 其他跳转方式

下面几种跳转方式我只偶尔用到，这里就简单介绍一下：

```lua
{ { "n", "x", "o" }, "X", function() require("flash").treesitter() end, { desc = "Flash Treesitter" } },
```

按下 `X` 后，flash 会借助 Tree-sitter 为光标所在位置的各级语法节点（如表达式、语句、函数体）打上标签，按对应标签即可直接选中或跳转到该语法结构。

```lua
{ "o", "r", function() require("flash").remote() end, { desc = "Remote Flash" } },
```

在操作符等待模式（operator-pending mode）下按 `r`，可以先选中屏幕另一处的目标范围，再执行待决操作（如删除、复制），完成后光标自动回到原位。

```lua
{ { "o", "x" }, "R", function() require("flash").treesitter_search() end, { desc = "Treesitter Search" } },
```

在操作符等待模式或可视模式下按 `R`，先用 Tree-sitter 选中一个语法节点作为搜索模式，再为屏幕中所有同类节点打上标签，按标签即可跳转或对该语法结构执行操作。

```lua
{ { "n", "v" }, "xw", function() require("flash").jump({ pattern = vim.fn.expand("<cword>") }) end, { desc = "Words" } },
```

按下 `xw` 后，flash 会直接以光标当前所在单词为搜索模式，为屏幕中所有相同单词打上标签，按标签即可跳转，省去手动输入搜索字符的步骤。

```lua
{ { "n", "v" }, "xr", function() require("flash").jump({ continue = true }) end, { desc = "Resume" } },
```

在上一次搜索的基础上继续查找下一个匹配位置，而不必重新输入搜索字符，实现连续跳转。
