# 3738. 替换至多一个元素后最长非递减子数组

> 英文原題：Longest Non-Decreasing Subarray After Replacing at Most One Element
> 難度：中等　|　日期：2026-12-16　|　[題目連結](https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/)　·　[中文站](https://leetcode.cn/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/)

> 翻譯來源：leetcode.cn

## 題目

给你一个整数数组 `nums`。

你被允许 **最多 **将数组中的一个元素替换为任何其他整数值。

返回在执行至多一次替换后，可以获得的 **最长非递减子数组 **的长度。

**子数组 **是数组中的一段连续的元素序列。

如果数组中的每个元素都大于或等于其前一个元素（如果存在），则称该数组为 **非递减 **的。

 

**示例 1:**

**输入:** nums = `[1,2,3,1,2]`

**输出:** 4

**解释:**

将 `nums[3] = 1` 替换为 3 得到数组 `[1, 2, 3, 3, 2]`。

最长非递减子数组是 `[1, 2, 3, 3]`，其长度为 4。

**示例 2:**

**输入:** nums = `[2,2,2,2,2]`

**输出:** 5

**解释:**

`nums` 中的所有元素都相等，因此它本身已是非递减的，整个 `nums` 构成一个长度为 5 的子数组。

 

**提示:**

- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Use prefix and suffix arrays

</details>

<details>
<summary>提示 2（點開）</summary>

> Create a prefix array where `pref[i]` denotes the maximum-length non-decreasing subarray ending at `i`

</details>

<details>
<summary>提示 3（點開）</summary>

> Create a suffix array where `suff[i]` denotes the maximum-length non-decreasing subarray starting at `i`

</details>

<details>
<summary>提示 4（點開）</summary>

> Let the initial maximum be `max(max(pref), max(suff))`

</details>

<details>
<summary>提示 5（點開）</summary>

> For each index `i`, try to combine the prefix ending at `i - 1` and the suffix starting at `i + 1` if possible; also consider the maximum without combining them

</details>

## 標籤

- 官方分類：数组、动态规划
- 我的標籤：（解完題後用 `python3 lcdaily.py tag longest-non-decreasing-subarray-after-replacing-at-most-one-element 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
