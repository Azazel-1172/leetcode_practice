# 2060. 同源字符串检测

> 英文原題：Check if an Original String Exists Given Two Encoded Strings
> 難度：困難　|　日期：2026-12-21　|　[題目連結](https://leetcode.com/problems/check-if-an-original-string-exists-given-two-encoded-strings/)　·　[中文站](https://leetcode.cn/problems/check-if-an-original-string-exists-given-two-encoded-strings/)

> 翻譯來源：leetcode.cn

## 題目

原字符串由小写字母组成，可以按下述步骤编码：

- 任意将其 **分割** 为由若干 **非空** 子字符串组成的一个 **序列** 。
- 任意选择序列中的一些元素（也可能不选择），然后将这些元素替换为元素各自的长度（作为一个数字型的字符串）。
- 重新 **顺次连接** 序列，得到编码后的字符串。

例如，编码 `"abcdefghijklmnop"` 的一种方法可以描述为：

- 将原字符串分割得到一个序列：`["ab", "cdefghijklmn", "o", "p"]` 。
- 选出其中第二个和第三个元素并分别替换为它们自身的长度。序列变为 `["ab", "12", "1", "p"]` 。
- 重新顺次连接序列中的元素，得到编码后的字符串：`"ab121p"` 。

给你两个编码后的字符串 `s1` 和 `s2` ，由小写英文字母和数字 `1-9` 组成。如果存在能够同时编码得到 `s1` 和 `s2` 原字符串，返回 `true` ；否则，返回 `false`。

**注意：**生成的测试用例满足 `s1` 和 `s2` 中连续数字数不超过 `3` 。

 

**示例 1：**

<pre><strong>输入：</strong>s1 = "internationalization", s2 = "i18n"
<strong>输出：</strong>true
<strong>解释：</strong>"internationalization" 可以作为原字符串
- "internationalization"
  -&gt; 分割：      ["internationalization"]
  -&gt; 不替换任何元素
  -&gt; 连接：      "internationalization"，得到 s1
- "internationalization"
  -&gt; 分割：      ["i", "nternationalizatio", "n"]
  -&gt; 替换：      ["i", "18",                 "n"]
  -&gt; 连接：      "i18n"，得到 s2</pre>

**示例 2：**

<pre><strong>输入：</strong>s1 = "l123e", s2 = "44"
<strong>输出：</strong>true
<strong>解释：</strong>"leetcode" 可以作为原字符串
- "leetcode"
  -&gt; 分割：       ["l", "e", "et", "cod", "e"]
  -&gt; 替换：       ["l", "1", "2",  "3",   "e"]
  -&gt; 连接：       "l123e"，得到 s1
- "leetcode"
  -&gt; 分割：       ["leet", "code"]
  -&gt; 替换：       ["4",    "4"]
  -&gt; 连接：       "44"，得到 s2</pre>

**示例 3：**

<pre><strong>输入：</strong>s1 = "a5b", s2 = "c5b"
<strong>输出：</strong>false
<strong>解释：</strong>不存在这样的原字符串
- 编码为 s1 的字符串必须以字母 'a' 开头
- 编码为 s2 的字符串必须以字母 'c' 开头</pre>

**示例 4：**

<pre><strong>输入：</strong>s1 = "112s", s2 = "g841"
<strong>输出：</strong>true
<strong>解释：</strong>"gaaaaaaaaaaaas" 可以作为原字符串
- "gaaaaaaaaaaaas"
  -&gt; 分割：       ["g", "aaaaaaaaaaaa", "s"]
  -&gt; 替换：       ["1", "12",           "s"]
  -&gt; 连接：       "112s"，得到 s1
- "gaaaaaaaaaaaas"
  -&gt; 分割：       ["g", "aaaaaaaa", "aaaa", "s"]
  -&gt; 替换：       ["g", "8",        "4",    "1"]
  -&gt; 连接         "g841"，得到 s2</pre>

**示例 5：**

<pre><strong>输入：</strong>s1 = "ab", s2 = "a2"
<strong>输出：</strong>false
<strong>解释：</strong>不存在这样的原字符串
- 编码为 s1 的字符串由两个字母组成
- 编码为 s2 的字符串由三个字母组成</pre>

 

**提示：**

- `1 <= s1.length, s2.length <= 40`
- `s1` 和 `s2` 仅由数字 `1-9` 和小写英文字母组成
- `s1` 和 `s2` 中连续数字数不超过 `3`

## 白話翻譯

（用自己的話重寫一次題目在問什麼：輸入是什麼、每一步要做什麼、答案是什麼）

## 提示 Hints （中文站未翻譯，以下為英文原文）

<details>
<summary>提示 1（點開）</summary>

> For s1 and s2, divide each into a sequence of single alphabet strings and digital strings. The problem now becomes comparing if two sequences are equal.

</details>

<details>
<summary>提示 2（點開）</summary>

> A single alphabet string has no variation, but a digital string has variations. For example: "124" can be interpreted as 1+2+4, 12+4, 1+24, and 124 wildcard characters.

</details>

<details>
<summary>提示 3（點開）</summary>

> There are four kinds of comparisons: a single alphabet vs another; a single alphabet vs a number, a number vs a single alphabet, and a number vs another number. In the case of a number vs another (a single alphabet or a number), can you decrease the number by the min length of both?

</details>

<details>
<summary>提示 4（點開）</summary>

> There is a recurrence relation in the search which ends when either a single alphabet != another, or one sequence ran out, or both sequences ran out.

</details>

## 標籤

- 官方分類：字符串、动态规划
- 我的標籤：（解完題後用 `python3 lcdaily.py tag check-if-an-original-string-exists-given-two-encoded-strings 遞迴 二元樹` 補上）

## 解題筆記

### 思路

（寫下你的想法）

### 複雜度

- 時間：O(?)
- 空間：O(?)

### 踩到的坑


## 面試官問答

（解完題後在 Claude Code 執行 `/lc-interview` 產生）
