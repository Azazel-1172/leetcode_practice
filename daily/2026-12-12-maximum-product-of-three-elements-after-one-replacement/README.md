# 3732. 一次替换后的三元素最大乘积

> 英文原題：Maximum Product of Three Elements After One Replacement
> 難度：中等　|　日期：2026-12-12　|　[題目連結](https://leetcode.com/problems/maximum-product-of-three-elements-after-one-replacement/)　·　[中文站](https://leetcode.cn/problems/maximum-product-of-three-elements-after-one-replacement/)

> 翻譯來源：leetcode.cn

## 題目

给你一个整数数组 `nums`。

你 **必须 **将数组中的 **恰好一个 **元素替换为范围 `[-10^5, 10^5]`（包含边界）内的 **任意 **整数。

在进行这一替换操作后，请确定从修改后的数组中选择 **任意三个互不相同的下标 **对应的元素所能得到的 **最大乘积 **。

返回一个整数，表示可以达到的 **最大乘积 **。

 

**示例 1：**

**输入：** nums = `[-5,7,0]`

**输出：** 3500000

**解释：**

用 -10^5 替换 0，可得数组 `[-5, 7, -10^5]`，其乘积为 `(-5) * 7 * (-10^5) = 3500000`。最大乘积为 3500000。

**示例 2：**

**输入：** nums = `[-4,-2,-1,-3]`

**输出：** 1200000

**解释：**

有两种方法可以达到最大乘积：

- `[-4, -2, -3]` → 将 -2 替换为 10^5 → 乘积为 `(-4) * 10^5 * (-3) = 1200000`。
- `[-4, -1, -3]` → 将 -1 替换为 10^5 → 乘积为 `(-4) * 10^5 * (-3) = 1200000`。

 最大乘积为 1200000。

**示例 3：**

**输入：** nums = `[0,10,0]`

**输出：** 0

**解释：**

无论将哪个元素替换为另一个整数，数组始终会包含 0。因此，三个元素的乘积始终为 0，最大乘积为 0。

 

**提示：**

- `3 <= nums.length <= 10^5`
- `-10^5 <= nums[i] <= 10^5`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> The answer is the product of the two largest values in `nums` and `10^5`.

</details>

## 標籤

- 官方分類：贪心、数组、数学、排序
- 我的標籤：（解完題後用 `python3 lcdaily.py tag maximum-product-of-three-elements-after-one-replacement 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
