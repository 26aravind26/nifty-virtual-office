# NIFTY Virtual Office

**Status: offline prototype | Paper trading only | No live orders**

This project explores whether an alert workflow for NIFTY options can be validated in stages before it is trusted even for paper decisions. It is not a trading recommendation or evidence of profitability.

## Workflow

Sample market data → signal rules → risk checks → alert preview → manual review → paper log.

The proposed live-data workflow adds market-data quality checks, defined signal filters, independent AI review, and Telegram delivery. The final decision stays manual. The exact signal rules and AI checks are not yet validated.

## What has been verified

| Check | Result | What it establishes |
| --- | --- | --- |
| Paper-replay build | 4 offline tests passed | Tested replay cases behaved as expected on sample data. |
| Separate offline build | 13 offline tests passed | Tested offline cases passed, including simulated Telegram responses. |
| Live Telegram, broker data, market sessions | Not yet verified | Offline results do not verify real alert delivery, data quality, or returns. |

These are separate test suites, not a single 17-test run. This README records prior results; the test code and logs are not part of this documentation commit.

## What to validate next

1. **Telegram:** Send one clearly labeled TEST alert and verify it arrives once in the intended chat.
2. **Read-only broker data:** Confirm contract identity, timestamps, lot size, and how missing or stale prices are handled. Keep order access off.
3. **14-session paper pilot:** Freeze the rules, record alerts and skips, and log simulated fills, fees, and slippage. Review operational failures separately from paper results. This is not proof of profitability.

## Risk example

With a ₹100 risk cap, a 5-point stop on an illustrative 65-unit lot implies ₹325 before fees and slippage. That example fails the cap and is skipped. No live execution.

## Updating this repository

When a milestone is verified, record its date, test setup, result, and what is still unverified. Keep future work marked as planned until there is evidence. Never commit credentials, broker tokens, chat IDs, or private logs.
