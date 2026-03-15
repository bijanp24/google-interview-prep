# 8.11 Coins

## Problem Statement

Given an infinite number of quarters (25 cents), dimes (10 cents), nickels (5 cents), and pennies (1 cent), write code to calculate the number of ways of representing n cents.

## Examples

- `n = 5` -> **2 ways**: {5}, {1,1,1,1,1}
- `n = 10` -> **4 ways**: {10}, {5,5}, {5,1,1,1,1,1}, {1,1,1,1,1,1,1,1,1,1}
- `n = 25` -> **13 ways**

## Constraints

- Coin denominations are [25, 10, 5, 1].
- Order doesn't matter: 5+1+1+1+1+1 is the same as 1+1+1+1+1+5.
- `n >= 0`.

## Hints

<details>
<summary>Hint 1</summary>

To avoid counting duplicates (different orderings), process coins in order -- once you move to a smaller coin, don't go back.

</details>

<details>
<summary>Hint 2</summary>

Recursive approach: for each coin, choose how many of that coin to use (0, 1, 2, ...), then recurse with the remaining amount and smaller coins.

</details>

<details>
<summary>Hint 3</summary>

Define `makeChange(amount, coins, index)` -- try `coin[index]` k times (where k goes from 0 up to `amount // coin[index]`), then recurse with `index + 1`.

</details>

<details>
<summary>Hint 4</summary>

Can convert to bottom-up DP table. `dp[i]` = number of ways to make change for amount `i`. Process one coin denomination at a time and update the table.

</details>

## Complexity Targets

- **Time:** O(n * num_coins)
- **Space:** O(n)
