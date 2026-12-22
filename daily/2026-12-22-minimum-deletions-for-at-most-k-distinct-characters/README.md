# 3545. 不同字符数量最多为 K 时的最少删除数

> 英文原題：Minimum Deletions for At Most K Distinct Characters
> 難度：簡單　|　日期：2026-12-22　|　[題目連結](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/)　·　[中文站](https://leetcode.cn/problems/minimum-deletions-for-at-most-k-distinct-characters/)

> 翻譯來源：leetcode.cn

## 題目

给你一个字符串 `s`（由小写英文字母组成）和一个整数 `k`。

你的任务是删除字符串中的一些字符（可以不删除任何字符），使得结果字符串中的 **不同字符数量 **最多为 `k`。

返回为达到上述目标所需删除的 **最小 **字符数量。

 

**示例 1：**

**输入：** s = "abc", k = 2

**输出：** 1

**解释：**

- `s` 有三个不同的字符：`'a'`、`'b'` 和 `'c'`，每个字符的出现频率为 1。
- 由于最多只能有 `k = 2` 个不同字符，需要删除某一个字符的所有出现。
- 例如，删除所有 `'c'` 后，结果字符串中的不同字符数最多为 `k`。因此，答案是 1。

**示例 2：**

**输入：** s = "aabb", k = 2

**输出：** 0

**解释：**

- `s` 有两个不同的字符（`'a'` 和 `'b'`），它们的出现频率分别为 2 和 2。
- 由于最多可以有 `k = 2` 个不同字符，不需要删除任何字符。因此，答案是 0。

**示例 3：**

**输入：** s = "yyyzz", k = 1

**输出：** 2

**解释：**

- `s` 有两个不同的字符（`'y'` 和 `'z'`），它们的出现频率分别为 3 和 2。
- 由于最多只能有 `k = 1` 个不同字符，需要删除某一个字符的所有出现。
- 删除所有 `'z'` 后，结果字符串中的不同字符数最多为 `k`。因此，答案是 2。

 

**提示：**

- `1 <= s.length <= 16`
- `1 <= k <= 16`
- `s` 仅由小写英文字母组成。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Compute the frequency of each character in `s` and collect these into a list `counts`.

</details>

<details>
<summary>提示 2（點開）</summary>

> Sort `counts` in ascending order.

</details>

<details>
<summary>提示 3（點開）</summary>

> Let `d` = (number of distinct characters) – `k`. If `d <= 0`, return 0.

</details>

<details>
<summary>提示 4（點開）</summary>

> Otherwise, the minimum deletions is the sum of the first `d` entries in `counts` (removing the `d` least-frequent characters).

</details>

## 標籤

- 官方分類：贪心、哈希表、字符串、计数、排序
- 我的標籤：（解完題後用 `python3 lcdaily.py tag minimum-deletions-for-at-most-k-distinct-characters 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
