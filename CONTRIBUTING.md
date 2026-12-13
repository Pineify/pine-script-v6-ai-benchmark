# Contributing to Pine Script v6 AI Compile Benchmark

Pull requests and issue reports are welcome for:

1. **Adding new models or agent harnesses**: Include all 30 generated `.pine` files from [`prompts.json`](./prompts.json), exact model ID, date, temperature, `max_tokens`, and real TradingView Pine Script v6 compiler diagnostics (distinguishing blocking errors from non-blocking warnings).
2. **Proposing new Pine Script v6 benchmark tasks**: Submit realistic, unambiguous TradingView indicator or strategy specifications targeting Pine v6 features (`enum`, `map`, `matrix`, `polyline`, UDTs, `request.security_lower_tf`, strategy risk controls, or webhook alerts).
3. **Auditing existing runs**: If you spot any discrepancy between a script in `scripts/` and its compiler diagnostic in `logs/`, open an issue citing the prompt ID and exact TradingView Pine Editor output.

Please do not include API keys, private tokens, or brokerage credentials in any pull request.
