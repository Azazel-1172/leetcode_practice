# 2104. 子数组范围和

> 英文原題：Sum of Subarray Ranges
> 難度：中等　|　日期：2026-12-20　|　[題目連結](https://leetcode.com/problems/sum-of-subarray-ranges/)　·　[中文站](https://leetcode.cn/problems/sum-of-subarray-ranges/)

> 翻譯來源：leetcode.cn

## 題目

给你一个整数数组 `nums` 。`nums` 中，子数组的 **范围** 是子数组中最大元素和最小元素的差值。

返回 `nums` 中 **所有** 子数组范围的 **和** *。*

子数组是数组中一个连续 **非空** 的元素序列。

 

**示例 1：**

<pre><strong>输入：</strong>nums = [1,2,3]
<strong>输出：</strong>4
<strong>解释：</strong>nums 的 6 个子数组如下所示：
[1]，范围 = 最大 - 最小 = 1 - 1 = 0
[2]，范围 = 2 - 2 = 0
[3]，范围 = 3 - 3 = 0
[1,2]，范围 = 2 - 1 = 1
[2,3]，范围 = 3 - 2 = 1
[1,2,3]，范围 = 3 - 1 = 2
所有范围的和是 0 + 0 + 0 + 1 + 1 + 2 = 4</pre>

**示例 2：**

<pre><strong>输入：</strong>nums = [1,3,3]
<strong>输出：</strong>4
<strong>解释：</strong>nums 的 6 个子数组如下所示：
[1]，范围 = 最大 - 最小 = 1 - 1 = 0
[3]，范围 = 3 - 3 = 0
[3]，范围 = 3 - 3 = 0
[1,3]，范围 = 3 - 1 = 2
[3,3]，范围 = 3 - 3 = 0
[1,3,3]，范围 = 3 - 1 = 2
所有范围的和是 0 + 0 + 0 + 2 + 0 + 2 = 4</pre>

**示例 3：**

<pre><strong>输入：</strong>nums = [4,-2,-3,4,1]
<strong>输出：</strong>59
<strong>解释：</strong>nums 中所有子数组范围的和是 59</pre>

 

**提示：**

- `1 <= nums.length <= 1000`
- `-10^9 <= nums[i] <= 10^9`

 

**进阶：**你可以设计一种时间复杂度为 `O(n)` 的解决方案吗？

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Can you get the max/min of a certain subarray by using the max/min of a smaller subarray within it?

</details>

<details>
<summary>提示 2（點開）</summary>

> Notice that the max of the subarray from index i to j is equal to max of (max of the subarray from index i to j-1) and nums[j].

</details>

## 標籤

- 官方分類：栈、数组、单调栈
- 我的標籤：（解完題後用 `python3 lcdaily.py tag sum-of-subarray-ranges 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
