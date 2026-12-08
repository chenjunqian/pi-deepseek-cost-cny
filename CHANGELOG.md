# Changelog

## [0.1.0] - 2026-12-08

- Initial release.
- Replaces Pi's built-in footer while a native `deepseek` model is active, pricing
  the session in CNY from DeepSeek's official price table (cache-hit input,
  cache-miss input, output; peak vs off-peak per message timestamp).
- Restores the stock footer automatically for every non-DeepSeek model.
- Refreshes the price table at most once every `deepseekCostCny.refreshHours`
  (default 24h), caches it in `~/.pi/agent/deepseek-cost-rates.json`, and keeps the
  last good table when a fetch fails.
- Adds `/ds-rates` (show the table in use) and `/ds-rates refresh` (force a fetch).
