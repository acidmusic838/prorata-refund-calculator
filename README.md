# Pro-rata refund calculator

Estimate the unused value of a fixed-term subscription. Download [index.html](index.html) using GitHub’s Download raw file button and open it in a modern browser. No installation, server or account is needed. Values stay in your browser.

## How to use it

Enter the price paid, total days and days already used. Count used days according to your subscription terms. Enter zero if service has not started. The result updates as you type.

The calculator multiplies the price by the fraction of days remaining. It uses integer arithmetic and rounds only the final amount to two decimal places, rounding ties up. The estimate excludes fees and policy adjustments.

## Example checks

| Price | Total days | Used days | Expected result |
| ---: | ---: | ---: | ---: |
| 90.00 | 30 | 10 | 60.00 |
| 8.00 | 3 | 0 | 8.00 |
| 8.00 | 3 | 3 | 0.00 |
| 0.01 | 2 | 1 | 0.01 |
| 8.00 | 3 | 4 | Input warning |

When reporting a problem, include fictional inputs and the expected result. Please omit personal or billing details.
