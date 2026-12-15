# 1992. 找到所有的农场组

> 英文原題：Find All Groups of Farmland
> 難度：中等　|　日期：2026-12-15　|　[題目連結](https://leetcode.com/problems/find-all-groups-of-farmland/)　·　[中文站](https://leetcode.cn/problems/find-all-groups-of-farmland/)

> 翻譯來源：leetcode.cn

## 題目

给你一个下标从 **0** 开始，大小为 `m x n` 的二进制矩阵 `land` ，其中 `0` 表示一单位的森林土地，`1` 表示一单位的农场土地。

为了让农场保持有序，农场土地之间以矩形的 **农场组** 的形式存在。每一个农场组都 **仅** 包含农场土地。且题目保证不会有两个农场组相邻，也就是说一个农场组中的任何一块土地都 **不会** 与另一个农场组的任何一块土地在四个方向上相邻。

`land` 可以用坐标系统表示，其中 `land` 左上角坐标为 `(0, 0)` ，右下角坐标为 `(m-1, n-1)` 。请你找到所有 **农场组** 最左上角和最右下角的坐标。一个左上角坐标为 `(r_1, c_1)` 且右下角坐标为 `(r_2, c_2)` 的 **农场组** 用长度为 4 的数组 `[r_1, c_1, r_2, c_2]` 表示。

请你返回一个二维数组，它包含若干个长度为 4 的子数组，每个子数组表示 `land` 中的一个 **农场组** 。如果没有任何农场组，请你返回一个空数组。可以以 **任意顺序** 返回所有农场组。

**示例 1：**

![](https://assets.leetcode.com/uploads/2021/07/27/screenshot-2021-07-27-at-12-23-15-copy-of-diagram-drawio-diagrams-net.png)

<pre><strong>输入：</strong>land = [[1,0,0],[0,1,1],[0,1,1]]
<strong>输出：</strong>[[0,0,0,0],[1,1,2,2]]
<strong>解释：</strong>
第一个农场组的左上角为 land[0][0] ，右下角为 land[0][0] 。
第二个农场组的左上角为 land[1][1] ，右下角为 land[2][2] 。</pre>

**示例 2：**

![](https://assets.leetcode.com/uploads/2021/07/27/screenshot-2021-07-27-at-12-30-26-copy-of-diagram-drawio-diagrams-net.png)

<pre><strong>输入：</strong>land = [[1,1],[1,1]]
<strong>输出：</strong>[[0,0,1,1]]
<strong>解释：</strong>
第一个农场组左上角为 land[0][0] ，右下角为 land[1][1] 。</pre>

**示例 3：**

![](https://assets.leetcode.com/uploads/2021/07/27/screenshot-2021-07-27-at-12-32-24-copy-of-diagram-drawio-diagrams-net.png)

<pre><strong>输入：</strong>land = [[0]]
<strong>输出：</strong>[]
<strong>解释：</strong>
没有任何农场组。</pre>

 

**提示：**

- `m == land.length`
- `n == land[i].length`
- `1 <= m, n <= 300`
- `land` 只包含 `0` 和 `1` 。
- 农场组都是 **矩形** 的形状。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Since every group of farmland is rectangular, the top left corner of each group will have the smallest x-coordinate and y-coordinate of any farmland in the group.

</details>

<details>
<summary>提示 2（點開）</summary>

> Similarly, the bottom right corner of each group will have the largest x-coordinate and y-coordinate of any farmland in the group.

</details>

<details>
<summary>提示 3（點開）</summary>

> Use DFS to traverse through different groups of farmlands and keep track of the smallest and largest x-coordinate and y-coordinates you have seen in each group.

</details>

## 標籤

- 官方分類：深度优先搜索、广度优先搜索、数组、矩阵
- 我的標籤：（解完題後用 `python3 lcdaily.py tag find-all-groups-of-farmland 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
