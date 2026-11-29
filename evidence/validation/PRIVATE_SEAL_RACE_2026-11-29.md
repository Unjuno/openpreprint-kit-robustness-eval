# Private seal race regression evidence

- Repository: `Unjuno/openpreprint-kit-robustness-eval`
- Tested source base: `56ca4713d98b270975b7e790d2701b1f8a74e294`
- Change under test: ownership-aware cleanup for exclusive key and receipt creation in `scripts/private_seal.py`; deterministic POSIX, Windows CREATE_NEW, and receipt collision regressions in `tests/test_private_seal.py`.
- Host: Windows 11 x64; Python 3.12; local checkout, not an independent machine.
- Command: `python -m unittest discover -s tests -v` with `GITHUB_REPOSITORY=Unjuno/openpreprint-kit-robustness-eval`.
- Result: 452 tests, 435 passed, 17 skipped, 0 failures, 0 errors.
- Skip reasons from raw output: 9 Windows symlink privilege unavailable; 6 POSIX-only checks (5 shell launcher tests plus 1 POSIX collision test); 2 Windows symlink tests require the `OPK_WINDOWS_SYMLINK_TESTS` opt-in on a suitably privileged Windows runner. The skip messages distinguish platform and capability limits; no test was forced to skip.
- Full raw log SHA-256: `43bcdaad38919af39ac4ec6218acbed5d1decec2387357eda18ff7b83a601b0cf`.
- Scope limitation: this is a local Windows run by the repository owner, not an independent review. GitHub-hosted CI remains necessary for merge eligibility.

