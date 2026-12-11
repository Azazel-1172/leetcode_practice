# 3983. 一次替换后的子序列

> 英文原題：Subsequence After One Replacement
> 難度：中等　|　日期：2026-12-11　|　[題目連結](https://leetcode.com/problems/subsequence-after-one-replacement/)　·　[中文站](https://leetcode.cn/problems/subsequence-after-one-replacement/)

> 翻譯來源：leetcode.cn

## 題目

给你两个由小写英文字母组成的字符串 `s` 和 `t`。

你最多可以选择 `s` 中的一个下标，并将该下标处的字符** 替换** 为任意小写英文字母。

如果可以使 `s` 成为 `t` 的一个** 子序列**，则返回 `true`；否则返回 `false`。

**子序列** 是指通过删除另一个字符串中的某些字符或不删除任何字符，并且不改变剩余字符相对顺序后得到的字符串。

 

**示例 1：**

**输入：** s = "cat", t = "chat"

**输出：** true

**解释：**

- 将 `s[1]` 从 `'a'` 替换为 `'h'`，得到字符串 `"cht"`。
- `"cht"` 是 `"chat"` 的子序列，因为可以按顺序匹配 `'c'`、`'h'` 和 `'t'`。

**示例 2：**

**输入：** s = "plane", t = "apple"

**输出：** false

**解释：**

- 字符 `'p'`、`'l'` 和 `'e'` 可以在 `t` 中匹配，但其余字符无法在保持所需顺序的前提下匹配。
- 即使替换 `s` 中的任意一个字符，也无法使 `s` 成为 `t` 的子序列。

 

**提示：**

- `1 <= s.length, t.length <= 10^5`
- `s` 和 `t` 仅由小写英文字母组成。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> If `s.length > t.length`, the answer is `false`.

</details>

<details>
<summary>提示 2（點開）</summary>

> First check whether `s` is already a subsequence of `t`.

</details>

<details>
<summary>提示 3（點開）</summary>

> For each index `i` in `s`, compute the earliest position in `t` after matching `s[0..i-1]`, and the latest position in `t` before matching `s[i+1..s.length - 1]`.

</details>

<details>
<summary>提示 4（點開）</summary>

> Try each index `i` of `s` as the character to replace. The characters before `i` and after `i` must still be matchable in order inside `t`, with at least one unused position between them for the replaced character.

</details>

## 標籤

- 官方分類：双指针、字符串
- 我的標籤：（解完題後用 `python3 lcdaily.py tag subsequence-after-one-replacement 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
