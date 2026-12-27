# Requirements and design

Scenario B: Group order. These are design requirements; only the supplied Python
rules and tests are implemented in this coursework.

## Problem

Students sharing online-store orders can keep an order ready even when a
withdrawal leaves its total below the required 100 SAR. This happens while
changing a shared order online. The supplied code returns `ready` for
`order_status(99)`, despite the stated 100 SAR minimum. The goal is zero orders
below 100 SAR marked ready after a withdrawal.

## Functional requirements

- F1: Allow a new order only with 2 to 6 people inclusive and at least 100 SAR.
- F2: Charge each person their own items plus delivery cost divided equally by
  the number of people.
- F3: After a withdrawal, return `on_hold` below 100 SAR and `ready` at or above 100 SAR.

## Non-functional requirements

- N1: Each valid rule check shall finish within 1 second on a school laptop.
- N2: 100 repeated calls with identical valid inputs shall give identical outputs.

## User stories and acceptance criteria

1. As a student I want to create an eligible group order so that we can buy together.
   Given 6 people and 100 SAR, when I create an order, then it is accepted.
2. As a student I want the group limit checked so that the order stays eligible.
   Given 7 people and 100 SAR, when I create an order, then it is rejected.
3. As an organiser I want the total checked after a withdrawal so that we do not
   continue an ineligible order. Given the remaining total is 99 SAR, when a
   person leaves, then the order is `on_hold`.

## Modules

| Module | Does | Does not |
| --- | --- | --- |
| `rules.py` | Calculates eligibility, shares and status | Store orders or show screens |
| `orders.py` (planned) | Stores people and item totals | Decide eligibility or calculate status |
| `interface.py` (planned) | Reads input and displays results | Store orders or duplicate rule checks |

The last two modules are a design only. The workbook says not to add programs.

## Contract

`can_create(people: int, total_sar: int) -> bool`

Inputs are an integer people count and integer item total in SAR. The result is
True exactly when 2 <= people <= 6 and total_sar >= 100, otherwise False.
Out-of-range numeric inputs return False. The caller must validate types:
non-numeric inputs can raise TypeError in this starter function. There are no
database or network side effects.
