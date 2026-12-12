# SHRINCS validation evidence

These tests were run with Codex assistance and the account holder reviewed and approved the revised results for publication. The reproduction package contains deterministic public test fixtures, patches, scripts, and test logs. The [Chinese review report](review-zh.md) records the corrections and the limits of each experiment.

| Area | Result |
| --- | --- |
| BIP draft [#2407](https://github.com/bitcoin/bips/pull/2407) | 512 ordinary signing cases across every valid context length on both signing paths. The Python reference, 21Fruits C, and AppliedPQC Rust produced matching keys and signatures. Verification succeeded in both directions between Python and each independent implementation. |
| SLH-DSA draft [#156](https://github.com/SHRINCS/shrincs-bip/pull/156) | Test-only MGF1, macOS linking and assertion corrections. The same 76 NIST cases and 16 C comparison groups passed on the draft and when ported to the pinned staging and #167 snapshots. Independent OpenSSL checks covered the 76 NIST cases and six extra cross-signatures. |
| FXMSS and vectors [#144](https://github.com/SHRINCS/shrincs-bip/pull/144), [#167](https://github.com/SHRINCS/shrincs-bip/pull/167), [#170](https://github.com/SHRINCS/shrincs-bip/pull/170) | 21 wire-width samples. Both local profile combinations accepted ten positive cases and rejected 140 negative rows representing 137 distinct inputs, including nine C CLI key-length rejections. A separate verifier fixture exercises counter `0xffff`. |
| Bitcoin Script prototype | 16 local P2TR and P2MR transactions passed block validation on regtest. Default policy rejected all 16. The diagnostics cover 12 oversize stack items without an annex and four annex cases. These results apply to the pinned prototype. |
| Signer state, caches and tooling | 28 streamed state updates with 56 root comparisons, SQLite process-interruption and concurrent reservation experiments, 20 cache comparisons, four WOTS tests, and a Makefile patch for interpreter paths containing spaces. The persistence experiments cover application processes and transaction ordering. |

## Reproduce

Download [the evidence package](shrincs-reproduction.zip), unpack it, and run `python3 verify_bundle.py` to check the preserved results. The vector sources are obtained from pinned upstream commits with `sh restore-vector-sources.sh`; the other build and replay instructions are in the package. The public archive contains the reviewed evidence with the full upstream source snapshots retrieved separately.

The [all-context CSV](context-lengths.csv) SHA-256 is `6fa76aaf2c0a43e130d2931b7a702fd85b660550c3cd034eb10d232e752aaee1`. The public ZIP SHA-256 is `f929a1a1b27931cc2d6b886e4032b564a0c1ce2111f771782197e2aaa0cfd222`. The package's `SHA256SUMS` records the individual evidence files. The [audit log](audit-results.txt) identifies the original review ZIP used for the independent reruns.

- [SHA2-128f test patch for #156](slh-dsa-sha2-128f-compat.patch)
- [macOS linker test patch for #156](sphincs-linker-portability.patch)
- [Additional WOTS coverage](shrincs-wots-unit-tests.patch)
- [Makefile Python path patch](shrincs-python-path.patch)
