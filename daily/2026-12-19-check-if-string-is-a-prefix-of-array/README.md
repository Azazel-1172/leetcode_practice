# 1961. 检查字符串是否为数组前缀

> 英文原題：Check If String Is a Prefix of Array
> 難度：簡單　|　日期：2026-12-19　|　[題目連結](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/)　·　[中文站](https://leetcode.cn/problems/check-if-string-is-a-prefix-of-array/)

> 翻譯來源：leetcode.cn

## 題目

给你一个字符串 `s` 和一个字符串数组 `words` ，请你判断 `s` 是否为 `words` 的 **前缀字符串** 。

字符串 `s` 要成为 `words` 的 **前缀字符串** ，需要满足：`s` 可以由 `words` 中的前 `k`（`k` 为 **正数** ）个字符串按顺序相连得到，且 `k` 不超过 `words.length` 。

如果 `s` 是 `words` 的 **前缀字符串** ，返回 `true` ；否则，返回 `false` 。

 

**示例 1：**

<pre><strong>输入：</strong>s = "iloveleetcode", words = ["i","love","leetcode","apples"]
<strong>输出：</strong>true
<strong>解释：</strong>
s 可以由 "i"、"love" 和 "leetcode" 相连得到。</pre>

**示例 2：**

<pre><strong>输入：</strong>s = "iloveleetcode", words = ["apples","i","love","leetcode"]
<strong>输出：</strong>false
<strong>解释：</strong>
数组的前缀相连无法得到 s 。</pre>

 

**提示：**

- `1 <= words.length <= 100`
- `1 <= words[i].length <= 20`
- `1 <= s.length <= 1000`
- `words[i]` 和 `s` 仅由小写英文字母组成

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> There are only words.length prefix strings.

</details>

<details>
<summary>提示 2（點開）</summary>

> Create all of them and see if s is one of them.

</details>

## 標籤

- 官方分類：数组、双指针、字符串
- 我的標籤：（解完題後用 `python3 lcdaily.py tag check-if-string-is-a-prefix-of-array 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
