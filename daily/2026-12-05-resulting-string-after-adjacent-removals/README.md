# 3561. 移除相邻字符

> 英文原題：Resulting String After Adjacent Removals
> 難度：中等　|　日期：2026-12-05　|　[題目連結](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)　·　[中文站](https://leetcode.cn/problems/resulting-string-after-adjacent-removals/)

> 翻譯來源：leetcode.cn

## 題目

给你一个由小写英文字母组成的字符串 `s`。

你 **必须 **在字符串 `s` 中至少存在两个 **连续 **字符时，反复执行以下操作：

- 移除字符串中 **最左边 **的一对按照字母表 **连续 **的相邻字符（无论是按顺序还是逆序，例如 `'a'` 和 `'b'`，或 `'b'` 和 `'a'`）。
- 将剩余字符向左移动以填补空隙。

当无法再执行任何操作时，返回最终的字符串。

**注意：**字母表是循环的，因此 `'a'` 和 `'z'` 也视为连续。

 

**示例 1：**

**输入:** s = "abc"

**输出:** "c"

**解释:**

- 从字符串中移除 `"ab"`，剩下 `"c"`。
- 无法进行进一步操作。因此，所有可能移除操作后的最终字符串为 `"c"`。

**示例 2：**

**输入:** s = "adcb"

**输出:** ""

**解释:**

- 从字符串中移除 `"dc"`，剩下 `"ab"`。
- 从字符串中移除 `"ab"`，剩下 `""`。
- 无法进行进一步操作。因此，所有可能移除操作后的最终字符串为 `""`。

**示例 3：**

**输入:** s = "zadb"

**输出:** "db"

**解释:**

- 从字符串中移除 `"za"`，剩下 `"db"`。
- 无法进行进一步操作。因此，所有可能移除操作后的最终字符串为 `"db"`。

 

**提示:**

- `1 <= s.length <= 10^5`
- `s` 仅由小写英文字母组成。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Traverse the string from left to right and use a stack to perform the removals.

</details>

## 標籤

- 官方分類：栈、字符串、模拟
- 我的標籤：（解完題後用 `python3 lcdaily.py tag resulting-string-after-adjacent-removals 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
