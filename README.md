# GitHub Practice

Version: v2

## Refund rate exercise

This example uses four fictional paid orders: A, B, C and D. Orders A and B have refunds.

Refunded orders / paid orders = 2 / 4 = 50%.

## Counting rule

Count each paid order once, including partial refunds. If A has two refund events and B has one, two orders are still affected. Counting events after a left join gives 3 / 5 = 60%, which answers a different question.

If there are no paid orders, report N/A.
