# 2086. 喂食仓鼠的最小食物桶数

> 英文原題：Minimum Number of Food Buckets to Feed the Hamsters
> 難度：中等　|　日期：2026-12-07　|　[題目連結](https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/)　·　[中文站](https://leetcode.cn/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/)

> 翻譯來源：leetcode.cn

## 題目

给你一个下标从 **0** 开始的字符串 `hamsters` ，其中 `hamsters[i]`  要么是：

- `'H'` 表示有一个仓鼠在下标 `i` ，或者
- `'.'` 表示下标 `i` 是空的。

你将要在空的位置上添加一定数量的食物桶来喂养仓鼠。如果仓鼠的左边或右边至少有一个食物桶，就可以喂食它。更正式地说，如果你在位置 `i - 1` **或者** `i + 1` 放置一个食物桶，就可以喂养位置为 `i` 处的仓鼠。

在 **空的位置** 放置食物桶以喂养所有仓鼠的前提下，请你返回需要的 **最少** 食物桶数。如果无解请返回 `-1` 。

 

**示例 1：**

**

![](https://pic.leetcode.cn/1710141378-bfEGUX-image.png)

**

<pre><strong>输入：</strong>hamsters = "H..H"
<strong>输出：</strong>2
<strong>解释：</strong>
我们可以在下标为 1 和 2 处放食物桶。
可以发现如果我们只放置 1 个食物桶，其中一只仓鼠将得不到喂养。</pre>

**示例 2：**

**

![](https://pic.leetcode.cn/1710141384-oLAScv-image.png)

**

<pre><strong>输入：</strong>street = ".H.H."
<strong>输出：</strong>1
<strong>解释：</strong>
我们可以在下标为 2 处放置一个食物桶。</pre>

**示例 3：**

<pre><strong>输入：</strong>street = ".HHH."
<strong>输出：</strong>-1
<strong>解释：</strong>
如果我们如图那样在每个空位放置食物桶，下标 2 处的仓鼠将吃不到食物。</pre>

 

**提示：**

- `1 <= hamsters.length <= 10^5`
- `hamsters[i]` 要么是 `'H'` ，要么是 `'.'` 。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> When is it impossible to feed all the hamsters?

</details>

<details>
<summary>提示 2（點開）</summary>

> When one or more hamsters do not have an empty space adjacent to it.

</details>

<details>
<summary>提示 3（點開）</summary>

> Assuming all previous hamsters are fed. If there is a hamster at index i and you are able to place a bucket at index i - 1 or i + 1, where should you put it?

</details>

<details>
<summary>提示 4（點開）</summary>

> It is always better to place a bucket at index i + 1 because it can feed the next hamster as well.

</details>

## 標籤

- 官方分類：贪心、字符串、动态规划
- 我的標籤：（解完題後用 `python3 lcdaily.py tag minimum-number-of-food-buckets-to-feed-the-hamsters 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
