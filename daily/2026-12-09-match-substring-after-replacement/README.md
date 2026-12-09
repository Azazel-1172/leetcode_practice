# 2301. 替换字符后匹配

> 英文原題：Match Substring After Replacement
> 難度：困難　|　日期：2026-12-09　|　[題目連結](https://leetcode.com/problems/match-substring-after-replacement/)　·　[中文站](https://leetcode.cn/problems/match-substring-after-replacement/)

> 翻譯來源：leetcode.cn

## 題目

给你两个字符串 `s` 和 `sub` 。同时给你一个二维字符数组 `mappings` ，其中 `mappings[i] = [old_i, new_i]` 表示你可以将 `sub` 中任意数目的 `old_i` 字符替换为 `new_i` 。`sub` 中每个字符 **不能** 被替换超过一次。

如果使用 `mappings` 替换 0 个或者若干个字符，可以将 `sub` 变成 `s` 的一个子字符串，请你返回 `true`，否则返回 `false` 。

一个 **子字符串** 是字符串中连续非空的字符序列。

 

**示例 1：**

<pre><strong>输入：</strong>s = "fool3e7bar", sub = "leet", mappings = [["e","3"],["t","7"],["t","8"]]
<strong>输出：</strong>true
<strong>解释：</strong>将 sub 中第一个 'e' 用 '3' 替换，将 't' 用 '7' 替换。
现在 sub = "l3e7" ，它是 s 的子字符串，所以我们返回 true 。</pre>

**示例 2：**

<pre><strong>输入：</strong>s = "fooleetbar", sub = "f00l", mappings = [["o","0"]]
<strong>输出：</strong>false
<strong>解释：</strong>字符串 "f00l" 不是 s 的子串且没有可以进行的修改。
注意我们不能用 'o' 替换 '0' 。</pre>

**示例 3：**

<pre><strong>输入：</strong>s = "Fool33tbaR", sub = "leetd", mappings = [["e","3"],["t","7"],["t","8"],["d","b"],["p","b"]]
<strong>输出：</strong>true
<strong>解释：</strong>将 sub 里第一个和第二个 'e' 用 '3' 替换，用 'b' 替换 sub 里的 'd' 。
得到 sub = "l33tb" ，它是 s 的子字符串，所以我们返回 true 。</pre>

 

**提示：**

- `1 <= sub.length <= s.length <= 5000`
- `0 <= mappings.length <= 1000`
- `mappings[i].length == 2`
- `old_i != new_i`
- `s` 和 `sub` 只包含大写和小写英文字母和数字。
- `old_i` 和 `new_i` 是大写、小写字母或者是个数字。

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> Enumerate all substrings of s with the same length as sub, and compare each substring to sub for equality.

</details>

<details>
<summary>提示 2（點開）</summary>

> How can you quickly tell if a character of s can result from replacing the corresponding character in sub?

</details>

## 標籤

- 官方分類：数组、哈希表、字符串、字符串匹配
- 我的標籤：（解完題後用 `python3 lcdaily.py tag match-substring-after-replacement 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
