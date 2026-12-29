# 3530. 有向无环图中合法拓扑排序的最大利润

> 英文原題：Maximum Profit from Valid Topological Order in DAG
> 難度：困難　|　日期：2026-12-29　|　[題目連結](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/)　·　[中文站](https://leetcode.cn/problems/maximum-profit-from-valid-topological-order-in-dag/)

> 翻譯來源：leetcode.cn

## 題目

给你一个由 `n` 个节点组成的**有向无环图（DAG）**，节点编号从 `0` 到 `n - 1`，通过二维数组 `edges` 表示，其中 `edges[i] = [u_i, v_i]` 表示一条从节点 `u_i` 指向节点 `v_i` 的有向边。每个节点都有一个对应的 **得分 **，由数组 `score` 给出，其中 `score[i]` 表示节点 `i` 的得分。

你需要以 **有效的拓扑排序 **顺序处理这些节点。每个节点在处理顺序中被分配一个编号从 **1** 开始的位置。

将每个节点的得分乘以其在拓扑排序中的位置，然后求和，得到的值称为 **利润**。

请返回在所有合法拓扑排序中可获得的 **最大利润 **。

**拓扑排序 **是一个对 DAG 中所有节点的线性排序，使得每条有向边 `u → v` 中，节点 `u` 都出现在 `v` 之前。

 

**示例 1：**

**输入：** n = 2, edges = `[[0,1]]`, score = `[2,3]`

**输出：** 8

**解释：**

![示意圖](https://pic.leetcode.cn/1745660258-BXXGjv-screenshot-2025-03-11-at-021131.png)

节点 1 依赖于节点 0，因此一个合法顺序是 `[0, 1]`。

节点 处理顺序 得分 乘数 利润计算 0 第 1 个 2 1 2 × 1 = 2 1 第 2 个 3 2 3 × 2 = 6

所有合法拓扑排序中可获得的最大总利润是 `2 + 6 = 8`。

**示例 2：**

**输入：** n = 3, edges = `[[0,1],[0,2]]`, score = `[1,6,3]`

**输出：** 25

**解释：**

![](https://pic.leetcode.cn/1745660268-mJrEKY-screenshot-2025-03-11-at-023558.png)

节点 1 和 2 都依赖于节点 0，因此最优的合法顺序是 `[0, 2, 1]`。

节点 处理顺序 得分 乘数 利润计算 0 第 1 个 1 1 1 × 1 = 1 2 第 2 个 3 2 3 × 2 = 6 1 第 3 个 6 3 6 × 3 = 18

所有合法拓扑排序中可获得的最大总利润是 `1 + 6 + 18 = 25`。

 

**提示：**

- `1 <= n == score.length <= 22`
- `1 <= score[i] <= 10^5`
- `0 <= edges.length <= n * (n - 1) / 2`
- `edges[i] == [u_i, v_i]` 表示一条从 `u_i` 到 `v_i` 的有向边。
- `0 <= u_i, v_i < n`
- `u_i != v_i`
- 输入图 **保证 **是一个 **DAG**。
- 不存在重复的边。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Use bitmask dynamic programming.

</details>

<details>
<summary>提示 2（點開）</summary>

> States are `mask` = (bits such that if a bit is set, it means the corresponding node is removed).

</details>

<details>
<summary>提示 3（點開）</summary>

> Try maintaining the `degrees` across function calls.

</details>

## 標籤

- 官方分類：位运算、图、拓扑排序、数组、动态规划、位掩码
- 我的標籤：（解完題後用 `python3 lcdaily.py tag maximum-profit-from-valid-topological-order-in-dag 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
