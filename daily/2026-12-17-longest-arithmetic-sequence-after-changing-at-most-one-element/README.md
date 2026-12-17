# 3872. 替换最多一个元素后的最长等差子数组

> 英文原題：Longest Arithmetic Sequence After Changing At Most One Element
> 難度：中等　|　日期：2026-12-17　|　[題目連結](https://leetcode.com/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/)　·　[中文站](https://leetcode.cn/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/)

> 翻譯來源：leetcode.cn

## 題目

给你一个整数数组 `nums`。

如果子数组中相邻元素的差值是一个常数，那么这个子数组被称为 **等差子数组**。

你可以将 `nums` 中的** 最多 一个**元素替换为任意一个** 整数**。然后，从 `nums` 中选择一个等差子数组。

返回一个整数，该整数表示你可以选择的 **最长 **等差子数组的长度。

**子数组** 是数组中一段连续的元素序列。

 

**示例 1：**

**输入：** nums = `[9,7,5,10,1]`

**输出：** 5

**解释：**

- 将 `nums[3] = 10` 替换为 3，数组变为 `[9, 7, 5, 3, 1]`。
- 选择子数组 `[**9, 7, 5, 3, 1**]`，它是等差数组，相邻元素的公差为 -2。

**示例 2：**

**输入：** nums = `[1,2,6,7]`

**输出：** 3

**解释：**

- 将 `nums[0] = 1` 替换为 -2，数组变为 `[-2, 2, 6, 7]`。
- 选择子数组 `[**-2, 2, 6**, 7]`，它是等差数组，相邻元素的公差为 4。

 

**提示：**

- `4 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^5`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Precompute `L[i]` = length of longest arithmetic subarray ending at `i` using fixed differences.

</details>

<details>
<summary>提示 2（點開）</summary>

> Precompute `R[i]` = length of longest arithmetic subarray starting at `i`.

</details>

<details>
<summary>提示 3（點開）</summary>

> For each index `i` as the replaced element, check if neighbors allow a common difference `d = (nums[i+1] - nums[i-1]) / 2` and combine `L[i-1]` and `R[i+1]`.

</details>

<details>
<summary>提示 4（點開）</summary>

> Also consider extending only left or only right, and take the maximum over all positions.

</details>

## 標籤

- 官方分類：数组、枚举
- 我的標籤：（解完題後用 `python3 lcdaily.py tag longest-arithmetic-sequence-after-changing-at-most-one-element 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
