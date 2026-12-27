<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/wasm-fyi/.github/raw/main/profile/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/wasm-fyi/.github/raw/main/profile/header-light.svg">
    <img src="https://github.com/wasm-fyi/.github/raw/main/profile/header-light.svg" alt="wasm.fyi" width="100%">
  </picture>
</h1>

<p align="center">
  <a href="https://wasm.fyi">website</a> ·
  <a href="https://wasm.fyi/benchmarks">benchmarks</a> ·
  <a href="https://wasm.fyi/features">features</a> ·
  <a href="https://wasm.fyi/history">history</a> ·
  <a href="https://github.com/sponsors/JairusSW">sponsor</a>
</p>

Hi there! We benchmark the performance of WebAssembly runtimes so you don't have to!

This is built for the whole wasm community. If you're a runtime author, researcher, or something else, consider leaving an issue [here](https://github.com/wasm-fyi/government/issues) to apply to become a member of this org.

Please feel free to optimize against the public corpora set, though make sure that optimizations aren't corpora-specific and instead, general optimizations exclusively. This helps us keep better results.

To mitigate cheating, we do a few things:
- Regularly shuffle corpora around
- Obfuscate corpora with predetermined randomosity
- Maintain a private set of corpora which also weighs into benchmark results

Hopefully, with these in place, we can achieve fair results. If you do cheat (implement corpora-specific optimizations to fudge numbers), you may be taken down from wasm.fyi

If you'd like to see your runtime, open an issue [here](https://github.com/wasm-fyi/wasm.fyi/issues/new) and I'll do my best to add it.

We're also trying to democratize this project! So far, we have:
- [@Robbepop](https://github.com/Robbepop) - author of [wasmi](https://github.com/wasmi-labs/wasmi) interpreter
- [@Spotandjake](https://github.com/Spotandjake) - maintainer of the [grain](https://grain-lang.org/) language
- [@JairusSW](https://github.com/JairusSW) - author of [wago](https://github.com/wago-org/wago) runtime
- [@ttraenlker](https://github.com/ttraenkler) - author of [js2](https://github.com/loopdive/js2) and founder of [loopdive](https://loopdive.com/)

If you're interested, please open an issue [here](https://github.com/wasm-fyi/wasm.fyi/issues/new)
**Principles**

- **Real programs only** We all run wasm in prod, so we only use programs that'd be seen in real life scenarios.
- **Results are truth** If something fails, it shows up as failed for that week's run.
- **Reproducible** I also have a [cli](https://wasm.fyi/cli) available that lets you run corpora yourself
- **Correct** Each `.wasm` corpus is available [here](https://wasm.fyi/corpora) and contains expected outputs to check against

**Get involved**

- **Found something off?** [File an issue](https://github.com/wasm-fyi/wasm.fyi/issues)
- **Want to add a workload or runtime?** Start with the [contributing guide](https://github.com/wasm-fyi/wasm.fyi#readme) and the [methodology](https://github.com/wasm-fyi/wasm.fyi/blob/main/docs/wasmbench-integration.md)
- **Find it useful?** wasm.fyi is built and run free of charge. [Sponsoring](https://github.com/sponsors/JairusSW) keeps the benchmark machines running.

<p align="center">
  <sub>Made by wasm enthusiasts, for wasm enjoyers.</sub>
</p>
