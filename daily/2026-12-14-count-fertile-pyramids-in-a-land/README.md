# 2088. 统计农场中肥沃金字塔的数目

> 英文原題：Count Fertile Pyramids in a Land
> 難度：困難　|　日期：2026-12-14　|　[題目連結](https://leetcode.com/problems/count-fertile-pyramids-in-a-land/)　·　[中文站](https://leetcode.cn/problems/count-fertile-pyramids-in-a-land/)

> 翻譯來源：leetcode.cn

## 題目

有一个 **矩形网格** 状的农场，划分为 `m` 行 `n` 列的单元格。每个格子要么是 **肥沃的** （用 `1` 表示），要么是 **贫瘠** 的（用 `0` 表示）。网格图以外的所有与格子都视为贫瘠的。

农场中的 **金字塔** 区域定义如下：

1. 区域内格子数目 **大于 **`1` 且所有格子都是 **肥沃的** 。
2. 金字塔 **顶端** 是这个金字塔 **最上方** 的格子。金字塔的高度是它所覆盖的行数。令 `(r, c)` 为金字塔的顶端且高度为 `h` ，那么金字塔区域内包含的任一格子 `(i, j)` 需满足 `r <= i <= r + h - 1` **且** `c - (i - r) <= j <= c + (i - r)` 。

一个 **倒金字塔** 类似定义如下：

1. 区域内格子数目 **大于** `1` 且所有格子都是 **肥沃的** 。
2. 倒金字塔的 **顶端** 是这个倒金字塔 **最下方** 的格子。倒金字塔的高度是它所覆盖的行数。令 `(r, c)` 为金字塔的顶端且高度为 `h` ，那么金字塔区域内包含的任一格子 `(i, j)` 需满足 `r - h + 1 <= i <= r` **且** `c - (r - i) <= j <= c + (r - i)` 。

下图展示了部分符合定义和不符合定义的金字塔区域。黑色区域表示肥沃的格子。

![示意圖](https://assets.leetcode.com/uploads/2021/11/08/image.png)

给你一个下标从 **0** 开始且大小为 `m x n` 的二进制矩阵 `grid` ，它表示农场，请你返回 `grid` 中金字塔和倒金字塔的 **总数目** 。

 

**示例 1：**

![](https://assets.leetcode.com/uploads/2021/10/23/eg11.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/exa12.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/exa13.png)

<pre><strong>输入：</strong>grid = [[0,1,1,0],[1,1,1,1]]
<strong>输出：</strong>2
<strong>解释：</strong>
2 个可能的金字塔区域分别如上图蓝色和红色区域所示。
这个网格图中没有倒金字塔区域。
所以金字塔区域总数为 2 + 0 = 2 。</pre>

**示例 2：**

![](https://assets.leetcode.com/uploads/2021/10/23/eg21.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/exa22.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/exa23.png)

<pre><strong>输入：</strong>grid = [[1,1,1],[1,1,1]]
<strong>输出：</strong>2
<strong>解释：</strong>
金字塔区域如上图蓝色区域所示，倒金字塔如上图红色区域所示。
所以金字塔区域总数目为 1 + 1 = 2 。</pre>

**示例 3：**

![](https://assets.leetcode.com/uploads/2021/10/23/eg3.png)

<pre><strong>输入：</strong>grid = [[1,0,1],[0,0,0],[1,0,1]]
<strong>输出：</strong>0
<strong>解释：</strong>
网格图中没有任何金字塔或倒金字塔区域。</pre>

**示例 4：**

![](https://assets.leetcode.com/uploads/2021/10/23/eg41.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/eg42.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/eg43.png)

 

![](https://assets.leetcode.com/uploads/2021/10/23/eg44.png)

<pre><strong>输入：</strong>grid = [[1,1,1,1,0],[1,1,1,1,1],[1,1,1,1,1],[0,1,0,0,1]]
<strong>输出：</strong>13
<strong>解释：</strong>
有 7 个金字塔区域。上图第二和第三张图中展示了它们中的 3 个。
有 6 个倒金字塔区域。上图中最后一张图展示了它们中的 2 个。
所以金字塔区域总数目为 7 + 6 = 13.</pre>

 

**提示：**

- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 1000`
- `1 <= m * n <= 10^5`
- `grid[i][j]` 要么是 `0` ，要么是 `1` 。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Think about how dynamic programming can help solve the problem.

</details>

<details>
<summary>提示 2（點開）</summary>

> For any fixed cell (r, c), can you calculate the maximum height of the pyramid for which it is the apex? Let us denote this value as dp[r][c].

</details>

<details>
<summary>提示 3（點開）</summary>

> How will the values at dp[r+1][c-1] and dp[r+1][c+1] help in determining the value at dp[r][c]?

</details>

<details>
<summary>提示 4（點開）</summary>

> For the cell (r, c), is there a relation between the number of pyramids for which it serves as the apex and dp[r][c]? How does it help in calculating the answer?

</details>

## 標籤

- 官方分類：数组、动态规划、矩阵
- 我的標籤：（解完題後用 `python3 lcdaily.py tag count-fertile-pyramids-in-a-land 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
