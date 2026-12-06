# 2097. 合法重新排列数对

> 英文原題：Valid Arrangement of Pairs
> 難度：困難　|　日期：2026-12-06　|　[題目連結](https://leetcode.com/problems/valid-arrangement-of-pairs/)　·　[中文站](https://leetcode.cn/problems/valid-arrangement-of-pairs/)

> 翻譯來源：leetcode.cn

## 題目

给你一个下标从 **0** 开始的二维整数数组 `pairs` ，其中 `pairs[i] = [start_i, end_i]` 。如果 `pairs` 的一个重新排列，满足对每一个下标 `i` （ `1 <= i < pairs.length` ）都有 `end_i-1 == start_i`_ ，那么我们就认为这个重新排列是 `pairs` 的一个 **合法重新排列** 。

请你返回 **任意一个** `pairs` 的合法重新排列。

**注意：**数据保证至少存在一个 `pairs` 的合法重新排列。

 

**示例 1：**

<pre><strong>输入：</strong>pairs = [[5,1],[4,5],[11,9],[9,4]]
<strong>输出：</strong>[[11,9],[9,4],[4,5],[5,1]]
<strong>解释：
</strong>输出的是一个合法重新排列，因为每一个 end_i-1 都等于 start_i 。
end_0 = 9 == 9 = start_1
end_1 = 4 == 4 = start_2
end_2 = 5 == 5 = start_3</pre>

**示例 2：**

<pre><strong>输入：</strong>pairs = [[1,3],[3,2],[2,1]]
<strong>输出：</strong>[[1,3],[3,2],[2,1]]
<strong>解释：</strong>
输出的是一个合法重新排列，因为每一个 end_i-1 都等于 start_i 。
end_0 = 3 == 3 = start_1
end_1 = 2 == 2 = start_2
重新排列后的数组 [[2,1],[1,3],[3,2]] 和 [[3,2],[2,1],[1,3]] 都是合法的。</pre>

**示例 3：**

<pre><strong>输入：</strong>pairs = [[1,2],[1,3],[2,1]]
<strong>输出：</strong>[[1,2],[2,1],[1,3]]
<strong>解释：</strong>
输出的是一个合法重新排列，因为每一个 end_i-1 都等于 start_i 。
end_0 = 2 == 2 = start_1
end_1 = 1 == 1 = start_2</pre>

 

**提示：**

- `1 <= pairs.length <= 10^5`
- `pairs[i].length == 2`
- `0 <= start_i, end_i <= 10^9`
- `start_i != end_i`
- `pairs` 中不存在一模一样的数对。
- 至少 **存在** 一个合法的 `pairs` 重新排列。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Could you convert this into a graph problem?

</details>

<details>
<summary>提示 2（點開）</summary>

> Consider the pairs as edges and each number as a node.

</details>

<details>
<summary>提示 3（點開）</summary>

> We have to find an Eulerian path of this graph. Hierholzer’s algorithm can be used.

</details>

## 標籤

- 官方分類：深度优先搜索、图、数组、Eulerian Circuit、欧拉回路、Semi-Eulerian Graph
- 我的標籤：（解完題後用 `python3 lcdaily.py tag valid-arrangement-of-pairs 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
