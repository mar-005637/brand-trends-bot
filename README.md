# Brand Trends Bot

A Telegram bot that sends morning and evening reports on brand search interest for a portfolio of websites.

## What it does

- Collects Google Search Console metrics for each site: clicks, impressions, CTR and average position
- Tracks brand search interest with the Google Trends API, including comparison with competitors
- Sends a separate Telegram message for each brand twice a day
- Adds AI-generated hypotheses about why interest or traffic changed: shifts in demand, ranking changes, seasonality, Google updates

## Why

When traffic drops or grows, it is not always clear whether the cause is demand for the brand or the site's rankings. Combining Trends and Search Console data in one daily report makes this visible at a glance.

## Status

🚧 In development. Search Console integration is in progress; Google Trends API integration is planned once alpha access is granted.

## Stack

Python · Telegram Bot API · Google Search Console API · Google Trends API
