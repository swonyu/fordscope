# FordScope

[FordScope Diagnostics](https://github.com/swonyu/fordscope-diagnostics) includes a Python simulator and a local dashboard. You can [try the simulator](https://github.com/swonyu/fordscope-diagnostics#try-the-simulator) with Python 3.10 or later.

The demo leaves one module silent. The [scanner](https://github.com/swonyu/fordscope-diagnostics/blob/eb30b75d02533eb1f0db55d88069d92ca19bee02/src/fordscope/services/module_scan.py#L58-L76) marks it as absent. A module that declines every request for identification still counts as present because it replied. The [unit tests](https://github.com/swonyu/fordscope-diagnostics/blob/eb30b75d02533eb1f0db55d88069d92ca19bee02/tests/test_module_scan.py#L50-L62) cover both cases.

These results come from the simulator. Vehicle and adapter support remains unverified.
