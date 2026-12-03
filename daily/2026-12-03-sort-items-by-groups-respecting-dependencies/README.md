# 1203. 项目管理

> 英文原題：Sort Items by Groups Respecting Dependencies
> 難度：困難　|　日期：2026-12-03　|　[題目連結](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/)　·　[中文站](https://leetcode.cn/problems/sort-items-by-groups-respecting-dependencies/)

> 翻譯來源：leetcode.cn

## 題目

有 `n` 个项目，每个项目或者不属于任何小组，或者属于 `m` 个小组之一。`group[i]` 表示第 `i` 个项目所属的小组，如果第 `i` 个项目不属于任何小组，则 `group[i]` 等于 `-1`。项目和小组都是从零开始编号的。可能存在小组不负责任何项目，即没有任何项目属于这个小组。

请你帮忙按要求安排这些项目的进度，并返回排序后的项目列表：

- 同一小组的项目，排序后在列表中彼此相邻。
- 项目之间存在一定的依赖关系，我们用一个列表 `beforeItems` 来表示，其中 `beforeItems[i]` 表示在进行第 `i` 个项目前（位于第 `i` 个项目左侧）应该完成的所有项目。

如果存在多个解决方案，只需要返回其中任意一个即可。如果没有合适的解决方案，就请返回一个 **空列表 **。

 

**示例 1：**

**

![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2019/09/22/1359_ex1.png)

**

<pre><strong>输入：</strong>n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3,6],[],[],[]]
<strong>输出：</strong>[6,3,4,1,5,2,0,7]</pre>

**示例 2：**

<pre><strong>输入：</strong>n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3],[],[4],[]]
<strong>输出：</strong>[]
<strong>解释：</strong>与示例 1 大致相同，但是在排序后的列表中，4 必须放在 6 的前面。</pre>

 

**提示：**

- `1 <= m <= n <= 3 * 10^4`
- `group.length == beforeItems.length == n`
- `-1 <= group[i] <= m - 1`
- `0 <= beforeItems[i].length <= n - 1`
- `0 <= beforeItems[i][j] <= n - 1`
- `i != beforeItems[i][j]`
- `beforeItems[i]` 不含重复元素

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Think of it as a graph problem.

</details>

<details>
<summary>提示 2（點開）</summary>

> We need to find a topological order on the dependency graph.

</details>

<details>
<summary>提示 3（點開）</summary>

> Build two graphs, one for the groups and another for the items.

</details>

## 標籤

- 官方分類：深度优先搜索、广度优先搜索、图、拓扑排序、Directed Acyclic Graph
- 我的標籤：（解完題後用 `python3 lcdaily.py tag sort-items-by-groups-respecting-dependencies 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
