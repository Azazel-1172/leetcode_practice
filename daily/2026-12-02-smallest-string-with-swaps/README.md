# 1202. 交换字符串中的元素

> 英文原題：Smallest String With Swaps
> 難度：中等　|　日期：2026-12-02　|　[題目連結](https://leetcode.com/problems/smallest-string-with-swaps/)　·　[中文站](https://leetcode.cn/problems/smallest-string-with-swaps/)

> 翻譯來源：leetcode.cn

## 題目

给你一个字符串 `s`，以及该字符串中的一些「索引对」数组 `pairs`，其中 `pairs[i] = [a, b]` 表示字符串中的两个索引（编号从 0 开始）。

你可以 **任意多次交换** 在 `pairs` 中任意一对索引处的字符。

返回在经过若干次交换后，`s` 可以变成的按字典序最小的字符串。

 

**示例 1:**

<pre><strong>输入：</strong>s = "dcab", pairs = [[0,3],[1,2]]
<strong>输出：</strong>"bacd"
<strong>解释：</strong>
交换 s[0] 和 s[3], s = "bcad"
交换 s[1] 和 s[2], s = "bacd"</pre>

**示例 2：**

<pre><strong>输入：</strong>s = "dcab", pairs = [[0,3],[1,2],[0,2]]
<strong>输出：</strong>"abcd"
<strong>解释：</strong>
交换 s[0] 和 s[3], s = "bcad"
交换 s[0] 和 s[2], s = "acbd"
交换 s[1] 和 s[2], s = "abcd"</pre>

**示例 3：**

<pre><strong>输入：</strong>s = "cba", pairs = [[0,1],[1,2]]
<strong>输出：</strong>"abc"
<strong>解释：</strong>
交换 s[0] 和 s[1], s = "bca"
交换 s[1] 和 s[2], s = "bac"
交换 s[0] 和 s[1], s = "abc"</pre>

 

**提示：**

- `1 <= s.length <= 10^5`
- `0 <= pairs.length <= 10^5`
- `0 <= pairs[i][0], pairs[i][1] < s.length`
- `s` 中只含有小写英文字母

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Think of it as a graph problem.

</details>

<details>
<summary>提示 2（點開）</summary>

> Consider the pairs as connected nodes in the graph, what can you do with a connected component of indices ?

</details>

<details>
<summary>提示 3（點開）</summary>

> We can sort each connected component alone to get the lexicographically minimum string.

</details>

## 標籤

- 官方分類：深度优先搜索、广度优先搜索、并查集、数组、哈希表、字符串、排序
- 我的標籤：（解完題後用 `python3 lcdaily.py tag smallest-string-with-swaps 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
