# 1201. 丑数 III

> 英文原題：Ugly Number III
> 難度：中等　|　日期：2026-12-01　|　[題目連結](https://leetcode.com/problems/ugly-number-iii/)　·　[中文站](https://leetcode.cn/problems/ugly-number-iii/)

> 翻譯來源：leetcode.cn

## 題目

丑数是可以被 `a` **或** `b` **或** `c` 整除的 **正整数** 。

给你四个整数：`n` 、`a` 、`b` 、`c` ，请你设计一个算法来找出第 `n` 个丑数。

 

**示例 1：**

<pre><strong>输入：</strong>n = 3, a = 2, b = 3, c = 5
<strong>输出：</strong>4
<strong>解释：</strong>丑数序列为 2, 3, 4, 5, 6, 8, 9, 10... 其中第 3 个是 4。</pre>

**示例 2：**

<pre><strong>输入：</strong>n = 4, a = 2, b = 3, c = 4
<strong>输出：</strong>6
<strong>解释：</strong>丑数序列为 2, 3, 4, 6, 8, 9, 10, 12... 其中第 4 个是 6。</pre>

**示例 3：**

<pre><strong>输入：</strong>n = 5, a = 2, b = 11, c = 13
<strong>输出：</strong>10
<strong>解释：</strong>丑数序列为 2, 4, 6, 8, 10, 11, 12, 13... 其中第 5 个是 10。</pre>

 

**提示：**

- `1 <= n, a, b, c <= 10^9`
- `1 <= a * b * c <= 10^18`
- 本题结果在 `[1, 2 * 10^9]` 的范围内

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Write a function f(k) to determine how many ugly numbers smaller than k. As f(k) is non-decreasing, try binary search.

</details>

<details>
<summary>提示 2（點開）</summary>

> Find all ugly numbers in [1, LCM(a, b, c)] (LCM is Least Common Multiple). Use inclusion-exclusion principle to expand the result.

</details>

## 標籤

- 官方分類：数学、二分查找、组合数学、Number Theory、数论、Euclidean Algorithm、Greatest Common Divisor、Inclusion-Exclusion Principle
- 我的標籤：（解完題後用 `python3 lcdaily.py tag ugly-number-iii 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
