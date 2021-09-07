### 1. Two Sum
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

Example 1:

```python 
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Output: Because nums[0] + nums[1] == 9, we return [0, 1].
```

Example 2:

```python
Input: nums = [3,2,4], target = 6
Output: [1,2]
```

Example 3:

```python
Input: nums = [3,3], target = 6
Output: [0,1]
```

### 2. Reverse Integer
Given a signed 32-bit integer x, return x with its digits reversed. If reversing x causes the value to go outside the signed 32-bit integer range [-231, 231 - 1], then return 0.

Example 1:

```python
Input: x = 123
Output: 321
```
Example 2:

```python
Input: x = -123
Output: -321
```

Example 3:

```python
Input: x = 120
Output: 21
```

Example 4:

```python
Input: x = 0
Output: 0
```
### 3. Longest Common Prefix
Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string "".

Example 1:

```python
Input: strs = ["flower","flow","flight"]
Output: "fl"
```

Example 2:
```python
Input: strs = ["dog","racecar","car"]
Output: ""
Explanation: There is no common prefix among the input strings.
```

### 4. Valid Parentheses

Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

1. Open brackets must be closed by the same type of brackets.
2. Open brackets must be closed in the correct order.

Example 1:

```python
Input: s = "()"
Output: true

Example 2:
```

```python
Input: s = "()[]{}"
Output: true
```

Example 3:
```python
Input: s = "(]"
Output: false
```

Example 4:

```python
Input: s = "([)]"
Output: false
```

Example 5:

```python
Input: s = "{[]}"
Output: true
```
### 5. Length of Last Word
Given a string s consisting of some words separated by some number of spaces, return the length of the last word in the string.

A word is a maximal substring consisting of non-space characters only.

Example 1:

```python
Input: s = "Hello World"
Output: 5
Explanation: The last word is "World" with length 5.
```

Example 2:

```python
Input: s = "   fly me   to   the moon  "
Output: 4
Explanation: The last word is "moon" with length 4.
```

Example 3:

```python
Input: s = "luffy is still joyboy"
Output: 6
Explanation: The last word is "joyboy" with length 6.
```