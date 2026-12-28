# Changelog
## [1.1.22](https://github.com/squalomail/sqm-mc-magento1/releases/tag/1.1.22) - 2026-11-13
- Keep the SqualoMail store id, stock and price during cron product sync.
- Retry "already exist" conflicts as PATCH. Keep product updates and disabled-product deletions pending until SqualoMail accepts the batch.
- Reject parent IDs when resolving configurable cart variants from options, children or SKUs. Skip empty carts and avoid duplicate unsupported-product errors.
- Treat 204 batch responses as successful deletes, preserve disabled-product delete markers on 200 responses, and guard missing/non-string fields in batch error responses.
## [1.1.21](https://github.com/squalomail/sqm-mc-magento1/releases/tag/1.1.21) - 2021-01-08
- initial version
