# 1357. 每隔 n 个顾客打折

> 英文原題：Apply Discount Every n Orders
> 難度：中等　|　日期：2026-11-30　|　[題目連結](https://leetcode.com/problems/apply-discount-every-n-orders/)　·　[中文站](https://leetcode.cn/problems/apply-discount-every-n-orders/)

> 翻譯來源：leetcode.cn

## 題目

超市里正在举行打折活动，每隔 `n` 个顾客会得到 `discount` 的折扣。

超市里有一些商品，第 `i` 种商品为 `products[i]` 且每件单品的价格为 `prices[i]` 。

结账系统会统计顾客的数目，每隔 `n` 个顾客结账时，该顾客的账单都会打折，折扣为 `discount` （也就是如果原本账单为 `x` ，那么实际金额会变成 `x - (discount * x) / 100` ），然后系统会重新开始计数。

顾客会购买一些商品， `product[i]` 是顾客购买的第 `i` 种商品， `amount[i]` 是对应的购买该种商品的数目。

请你实现 `Cashier` 类：

- `Cashier(int n, int discount, int[] products, int[] prices)` 初始化实例对象，参数分别为打折频率 `n` ，折扣大小 `discount` ，超市里的商品列表 `products` 和它们的价格 `prices` 。
- `double getBill(int[] product, int[] amount)` 返回账单的实际金额（如果有打折，请返回打折后的结果）。返回结果与标准答案误差在 `10^-5` 以内都视为正确结果。

 

**示例 1：**

<pre><strong>输入</strong>
["Cashier","getBill","getBill","getBill","getBill","getBill","getBill","getBill"]
[[3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]],[[1,2],[1,2]],[[3,7],[10,10]],[[1,2,3,4,5,6,7],[1,1,1,1,1,1,1]],[[4],[10]],[[7,3],[10,10]],[[7,5,3,1,6,4,2],[10,10,10,9,9,9,7]],[[2,3,5],[5,3,2]]]
<strong>输出</strong>
[null,500.0,4000.0,800.0,4000.0,4000.0,7350.0,2500.0]
<strong>解释</strong>
Cashier cashier = new Cashier(3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]);
cashier.getBill([1,2],[1,2]);                        // 返回 500.0, 账单金额为 = 1 * 100 + 2 * 200 = 500.
cashier.getBill([3,7],[10,10]);                      // 返回 4000.0
cashier.getBill([1,2,3,4,5,6,7],[1,1,1,1,1,1,1]);    // 返回 800.0 ，账单原本为 1600.0 ，但由于该顾客是第三位顾客，他将得到 50% 的折扣，所以实际金额为 1600 - 1600 * (50 / 100) = 800 。
cashier.getBill([4],[10]);                           // 返回 4000.0
cashier.getBill([7,3],[10,10]);                      // 返回 4000.0
cashier.getBill([7,5,3,1,6,4,2],[10,10,10,9,9,9,7]); // 返回 7350.0 ，账单原本为 14700.0 ，但由于系统计数再次达到三，该顾客将得到 50% 的折扣，实际金额为 7350.0 。
cashier.getBill([2,3,5],[5,3,2]);                    // 返回 2500.0</pre>

 

**提示：**

- `1 <= n <= 10^4`
- `0 <= discount <= 100`
- `1 <= products.length <= 200`
- `1 <= products[i] <= 200`
- `products` 列表中 **不会** 有重复的元素。
- `prices.length == products.length`
- `1 <= prices[i] <= 1000`
- `1 <= product.length <= products.length`
- `product[i]` 在 `products` 出现过。
- `amount.length == product.length`
- `1 <= amount[i] <= 1000`
- 最多有 `1000` 次对 `getBill` 函数的调用。
- 返回结果与标准答案误差在 `10^-5` 以内都视为正确结果。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Keep track of the count of the customers.

</details>

<details>
<summary>提示 2（點開）</summary>

> Check if the count of the customers is divisible by n then apply the discount formula.

</details>

## 標籤

- 官方分類：设计、数组、哈希表
- 我的標籤：（解完題後用 `python3 lcdaily.py tag apply-discount-every-n-orders 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
