# 3884. 双端字符匹配

> 英文原題：First Matching Character From Both Ends
> 難度：簡單　|　日期：2026-12-04　|　[題目連結](https://leetcode.com/problems/first-matching-character-from-both-ends/)　·　[中文站](https://leetcode.cn/problems/first-matching-character-from-both-ends/)

> 翻譯來源：leetcode.cn

## 題目

给你一个长度为 `n` 的字符串 `s`，其中只包含小写英文字母。

返回最小的下标 `i`，使得 `s[i] == s[n - i - 1]`。

如果不存在这样的下标，返回 `-1`。

 

**示例 1：**

**输入：** s = "abcacbd"

**输出：** 1

**解释：**

在下标 `i = 1` 处，`s[1]` 和 `s[5]` 的值均为 `'b'`。

没有更小的下标满足条件，因此答案是 1。

**示例 2：**

**输入：** s = "abc"

**输出：** 1

**解释：**

​​​​​​​在下标 `i = 1` 处，左右对应位置重合，因此字符均为 `'b'`。

没有更小的下标满足条件，因此答案是 1。

**示例 3：**

**输入：** s = "abcdab"

**输出：** -1

**解释：**

​​​​​​​对于每个下标 `i`，位置 `i` 和 `n - i - 1` 的字符均不相同。

因此，不存在有效下标，答案是 `-1`。

 

**提示：**

- `1 <= n == s.length <= 100`
- `s` 仅包含小写英文字母。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Use two pointers

</details>

## 標籤

- 官方分類：双指针、字符串
- 我的標籤：（解完題後用 `python3 lcdaily.py tag first-matching-character-from-both-ends 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
