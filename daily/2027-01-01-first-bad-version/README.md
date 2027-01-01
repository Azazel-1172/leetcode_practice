# 278. 第一个错误的版本

> 英文原題：First Bad Version
> 難度：簡單　|　日期：2027-01-01　|　[題目連結](https://leetcode.com/problems/first-bad-version/)　·　[中文站](https://leetcode.cn/problems/first-bad-version/)

> 翻譯來源：leetcode.cn

## 題目

你是产品经理，目前正在带领一个团队开发新的产品。不幸的是，你的产品的最新版本没有通过质量检测。由于每个版本都是基于之前的版本开发的，所以错误的版本之后的所有版本都是错的。

假设你有 `n` 个版本 `[1, 2, ..., n]`，你想找出导致之后所有版本出错的第一个错误的版本。

你可以通过调用 `bool isBadVersion(version)` 接口来判断版本号 `version` 是否在单元测试中出错。实现一个函数来查找第一个错误的版本。你应该尽量减少对调用 API 的次数。

  

**示例 1：**

<pre><strong>输入：</strong>n = 5, bad = 4
<strong>输出：</strong>4
<strong>解释：</strong>
调用 isBadVersion(3) -&gt; false
调用 isBadVersion(5) -&gt; true
调用 isBadVersion(4) -&gt; true
所以，4 是第一个错误的版本。</pre>

**示例 2：**

<pre><strong>输入：</strong>n = 1, bad = 1
<strong>输出：</strong>1</pre>

 

**提示：**

- `1 <= bad <= n <= 2^31 - 1`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 標籤

- 官方分類：二分查找、交互
- 我的標籤：（解完題後用 `python3 lcdaily.py tag first-bad-version 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
