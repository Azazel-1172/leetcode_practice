# 2053. 数组中第 K 个独一无二的字符串

> 英文原題：Kth Distinct String in an Array
> 難度：簡單　|　日期：2026-12-30　|　[題目連結](https://leetcode.com/problems/kth-distinct-string-in-an-array/)　·　[中文站](https://leetcode.cn/problems/kth-distinct-string-in-an-array/)

> 翻譯來源：leetcode.cn

## 題目

**独一无二的字符串** 指的是在一个数组中只出现过 **一次** 的字符串。

给你一个字符串数组 `arr` 和一个整数 `k` ，请你返回 `arr` 中第 `k` 个 **独一无二的字符串** 。如果 **少于** `k` 个独一无二的字符串，那么返回 **空字符串** `""` 。

注意，按照字符串在原数组中的 **顺序** 找到第 `k` 个独一无二字符串。

 

**示例 1:**

<pre><strong>输入：</strong>arr = ["d","b","c","b","c","a"], k = 2
<strong>输出：</strong>"a"
<strong>解释：</strong>
arr 中独一无二字符串包括 "d" 和 "a" 。
"d" 首先出现，所以它是第 1 个独一无二字符串。
"a" 第二个出现，所以它是 2 个独一无二字符串。
由于 k == 2 ，返回 "a" 。</pre>

**示例 2:**

<pre><strong>输入：</strong>arr = ["aaa","aa","a"], k = 1
<strong>输出：</strong>"aaa"
<strong>解释：</strong>
arr 中所有字符串都是独一无二的，所以返回第 1 个字符串 "aaa" 。</pre>

**示例 3：**

<pre><strong>输入：</strong>arr = ["a","b","a"], k = 3
<strong>输出：</strong>""
<strong>解释：</strong>
唯一一个独一无二字符串是 "b" 。由于少于 3 个独一无二字符串，我们返回空字符串 "" 。</pre>

 

**提示：**

- `1 <= k <= arr.length <= 1000`
- `1 <= arr[i].length <= 5`
- `arr[i]` 只包含小写英文字母。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Try 'mapping' the strings to check if they are unique or not.

</details>

## 標籤

- 官方分類：数组、哈希表、字符串、计数
- 我的標籤：（解完題後用 `python3 lcdaily.py tag kth-distinct-string-in-an-array 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
