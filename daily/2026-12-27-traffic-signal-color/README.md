# 3894. 交通信号灯的颜色

> 英文原題：Traffic Signal Color
> 難度：簡單　|　日期：2026-12-27　|　[題目連結](https://leetcode.com/problems/traffic-signal-color/)　·　[中文站](https://leetcode.cn/problems/traffic-signal-color/)

> 翻譯來源：leetcode.cn

## 題目

给你一个整数 `timer`，表示交通信号灯上的剩余时间（以秒为单位）。

信号灯遵循以下规则：

- 如果 `timer == 0`，信号灯为 `"Green"`
- 如果 `timer == 30`，信号灯为 `"Orange"`
- 如果 `30 < timer <= 90`，信号灯为 `"Red"`

返回信号灯的当前状态。如果均不满足上述条件，返回 `"Invalid"`。

 

**示例 1：**

**输入：** timer = 60

**输出：** "Red"

**解释：**

因为 `timer = 60`，且 `30 < timer <= 90`，所以答案是 `"Red"`。

**示例 2：**

**输入：** timer = 5

**输出：** "Invalid"

**解释：**

因为 `timer = 5`，不满足任何给定的条件，所以答案是 `"Invalid"`。

 

**提示：**

- `0 <= timer <= 1000`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Simulate as described

</details>

## 標籤

- 官方分類：数学、字符串、模拟
- 我的標籤：（解完題後用 `python3 lcdaily.py tag traffic-signal-color 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
