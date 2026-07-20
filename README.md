# Longest Valid Parentheses

## Problem Statement

Given a string containing only '(' and ')', return the length of the longest valid parentheses substring.

## Approach

This solution uses a Stack to keep track of indices.

- Push -1 initially.
- Push index for '('.
- Pop for ')'.
- If stack becomes empty, push current index.
- Otherwise calculate the current valid length.

## Time Complexity

O(n)

## Space Complexity

O(n)

## Sample Output

Input: (()
Output: 2

Input: )()())
Output: 4

Input: ""
Output: 0