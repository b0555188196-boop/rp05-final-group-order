# Group Order Split

## About

Group Order Split defines and tests rules for students sharing an online-store order.
An order needs 2 to 6 people and at least 100 SAR in items. Each person pays for
their own items plus an equal share of delivery. If someone leaves and the total
falls below 100 SAR, the order goes on hold.

## How to use it

1. Form a group of 2 to 6 people and total the cost of their items.
2. Check that the total is at least 100 SAR, then add each person's items to
   their equal share of delivery: `person_share(items_sar, delivery_sar, people)`.
3. Recalculate the total after a withdrawal. Check `order_status(total_sar)`;
   an order below 100 SAR is `on_hold` and one at or above 100 SAR is `ready`.

The three steps describe the intended product workflow. This coursework contains
Python rule functions and tests; a website, checkout and payment system are not implemented.

To run the supplied checks with Python 3:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

There are six checks: the two supplied examples and our four new cases.

| Case | Function and inputs | Expected result |
| --- | --- | --- |
| TC1 | `can_create(6, 100)` | `True` |
| TC2 | `can_create(7, 100)` | `False` |
| TC3 | `order_status(99)` | `"on_hold"` |
| TC4 | `order_status(100)` | `"ready"` |

## How to add a change

1. Open an issue, create a branch with your name, and commit the change with a
   clear message. Do not put new work directly on `main`.
2. Push your branch, open a pull request, fill in the provided template and run
   the tests. For a bug fix, include `Closes #<actual-issue-number>`.
3. Ask a teammate to review. A different teammate merges after approval and
   successful tests; never merge your own pull request.

## Team

| Name | Role | Proposed personal branch | GitHub username |
| --- | --- | --- | --- |
| باسل الشهابي | Product Owner | `docs-basil` | `b0555188196-boop` |
| احمد سندي | Software Developer | `fix-ahmed-sindi` | `250531-ai` |
| باسم هاشم | QA Tester | `bug-basem-hashim` | `baezxv535-create` |
| احمد الغامدي | QA Engineer | `tests-ahmed-alghamdi` | `ahmedalthfed-pixel` |

Repository: https://github.com/b0555188196-boop/rp05-final-group-order

All four GitHub usernames were supplied by the team. Collaborator invitations
were sent to 250531-ai, ahmedalthfed-pixel and baezxv535-create.
The branches listed above are the planned personal branches; their existence
does not imply each teammate has contributed or reviewed the work yet.

This publication is being completed at the owner's request before teammate
reviews. No teammate approvals or contributions are claimed. The coursework's
remaining collaboration requirements still need to be completed.

