# 2295. 替换数组中的元素

> 英文原題：Replace Elements in an Array
> 難度：中等　|　日期：2026-12-10　|　[題目連結](https://leetcode.com/problems/replace-elements-in-an-array/)　·　[中文站](https://leetcode.cn/problems/replace-elements-in-an-array/)

> 翻譯來源：leetcode.cn

## 題目

给你一个下标从 **0** 开始的数组 `nums` ，它包含 `n` 个 **互不相同** 的正整数。请你对这个数组执行 `m` 个操作，在第 `i` 个操作中，你需要将数字 `operations[i][0]` 替换成 `operations[i][1]` 。

题目保证在第 `i` 个操作中：

- `operations[i][0]` 在 `nums` 中存在。
- `operations[i][1]` 在 `nums` 中不存在。

请你返回执行完所有操作后的数组。

 

**示例 1：**

<pre><strong>输入：</strong>nums = [1,2,4,6], operations = [[1,3],[4,7],[6,1]]
<strong>输出：</strong>[3,2,7,1]
<strong>解释：</strong>我们对 nums 执行以下操作：
- 将数字 1 替换为 3 。nums 变为 [<em><strong>3</strong></em>,2,4,6] 。
- 将数字 4 替换为 7 。nums 变为 [3,2,<em><strong>7</strong></em>,6] 。
- 将数字 6 替换为 1 。nums 变为 [3,2,7,<em><strong>1</strong></em>] 。
返回最终数组 [3,2,7,1] 。</pre>

**示例 2：**

<pre><strong>输入：</strong>nums = [1,2], operations = [[1,3],[2,1],[3,2]]
<strong>输出：</strong>[2,1]
<strong>解释：</strong>我们对 nums 执行以下操作：
- 将数字 1 替换为 3 。nums 变为 [<em><strong>3</strong></em>,2] 。
- 将数字 2 替换为 1 。nums 变为 [3,<em><strong>1</strong></em>] 。
- 将数字 3 替换为 2 。nums 变为 [<em><strong>2</strong></em>,1] 。
返回最终数组 [2,1] 。</pre>

 

**提示：**

- `n == nums.length`
- `m == operations.length`
- `1 <= n, m <= 10^5`
- `nums` 中所有数字 **互不相同** 。
- `operations[i].length == 2`
- `1 <= nums[i], operations[i][0], operations[i][1] <= 10^6`
- 在执行第 `i` 个操作时，`operations[i][0]` 在 `nums` 中存在。
- 在执行第 `i` 个操作时，`operations[i][1]` 在 `nums` 中不存在。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Can you think of a data structure that will allow you to store the position of each number?

</details>

<details>
<summary>提示 2（點開）</summary>

> Use that data structure to instantly replace a number with its new value.

</details>

## 標籤

- 官方分類：数组、哈希表、模拟
- 我的標籤：（解完題後用 `python3 lcdaily.py tag replace-elements-in-an-array 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
