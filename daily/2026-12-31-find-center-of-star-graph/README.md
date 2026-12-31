# 1791. 找出星型图的中心节点

> 英文原題：Find Center of Star Graph
> 難度：簡單　|　日期：2026-12-31　|　[題目連結](https://leetcode.com/problems/find-center-of-star-graph/)　·　[中文站](https://leetcode.cn/problems/find-center-of-star-graph/)

> 翻譯來源：leetcode.cn

## 題目

有一个无向的 **星型** 图，由 `n` 个编号从 `1` 到 `n` 的节点组成。星型图有一个 **中心** 节点，并且恰有 `n - 1` 条边将中心节点与其他每个节点连接起来。

给你一个二维整数数组 `edges` ，其中 `edges[i] = [u_i, v_i]` 表示在节点 `u_i` 和 `v_i` 之间存在一条边。请你找出并返回 `edges` 所表示星型图的中心节点。

 

**示例 1：**

![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2021/03/14/star_graph.png)

<pre><strong>输入：</strong>edges = [[1,2],[2,3],[4,2]]
<strong>输出：</strong>2
<strong>解释：</strong>如上图所示，节点 2 与其他每个节点都相连，所以节点 2 是中心节点。</pre>

**示例 2：**

<pre><strong>输入：</strong>edges = [[1,2],[5,1],[1,3],[1,4]]
<strong>输出：</strong>1</pre>

 

**提示：**

- `3 <= n <= 10^5`
- `edges.length == n - 1`
- `edges[i].length == 2`
- `1 <= u_i, v_i <= n`
- `u_i != v_i`
- 题目数据给出的 `edges` 表示一个有效的星型图

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> The center is the only node that has more than one edge.

</details>

<details>
<summary>提示 2（點開）</summary>

> The center is also connected to all other nodes.

</details>

<details>
<summary>提示 3（點開）</summary>

> Any two edges must have a common node, which is the center.

</details>

## 標籤

- 官方分類：图
- 我的標籤：（解完題後用 `python3 lcdaily.py tag find-center-of-star-graph 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
