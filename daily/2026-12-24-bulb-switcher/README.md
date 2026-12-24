# 319. 灯泡开关

> 英文原題：Bulb Switcher
> 難度：中等　|　日期：2026-12-24　|　[題目連結](https://leetcode.com/problems/bulb-switcher/)　·　[中文站](https://leetcode.cn/problems/bulb-switcher/)

> 翻譯來源：leetcode.cn

## 題目

初始时有 `n`* *个灯泡处于关闭状态。第一轮，你将会打开所有灯泡。接下来的第二轮，你将会每两个灯泡关闭第二个。

第三轮，你每三个灯泡就切换第三个灯泡的开关（即，打开变关闭，关闭变打开）。第 `i` 轮，你每 `i` 个灯泡就切换第 `i` 个灯泡的开关。直到第 `n` 轮，你只需要切换最后一个灯泡的开关。

找出并返回 `n`* *轮后有多少个亮着的灯泡。

 

**示例 1：**

![](https://assets.leetcode.com/uploads/2020/11/05/bulb.jpg)

<pre><strong>输入：</strong>n =<strong> </strong>3
<strong>输出：</strong>1
<strong>解释：</strong>
初始时, 灯泡状态 <strong>[关闭, 关闭, 关闭]</strong>.
第一轮后, 灯泡状态 <strong>[开启, 开启, 开启]</strong>.
第二轮后, 灯泡状态 <strong>[开启, 关闭, 开启]</strong>.
第三轮后, 灯泡状态 <strong>[开启, 关闭, 关闭]</strong>.

你应该返回 1，因为只有一个灯泡还亮着。</pre>

**示例 2：**

<pre><strong>输入：</strong>n = 0
<strong>输出：</strong>0</pre>

**示例 3：**

<pre><strong>输入：</strong>n = 1
<strong>输出：</strong>1</pre>

 

**提示：**

- `0 <= n <= 10^9`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 標籤

- 官方分類：脑筋急转弯、数学
- 我的標籤：（解完題後用 `python3 lcdaily.py tag bulb-switcher 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
