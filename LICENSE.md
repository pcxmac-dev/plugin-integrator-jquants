# Licence requirements: plugin-integrator-jquants

What this repository's licence allows, what the parts that are not ours ask, and what the data it fetches allows.

## This repository's code

The code in this repository is released under the BSD Zero Clause License (**0BSD**); the full text is in
[LICENSE](LICENSE). You may use, copy, modify and distribute it for any purpose, with or without fee, with no
conditions at all: no notice to keep, no credit to give. It comes with no warranty.

The copyright holder (the Liminal authors, pcxmac-dev) may release future versions under a stricter licence. Every
version already released stays 0BSD for good. Outside contributions are accepted only under 0BSD terms that keep that
freedom: a contribution is licensed under 0BSD, and may be released later under a stricter licence with the rest.

## Third-party parts in this repository

None. The tests hold a few rows written in the provider's formats (codes, names, dates, prices) to feed a fake session; no file of the provider's is copied in.

## Dependencies (installed, not included)

Declared in `pyproject.toml`: only `liminal-libs`, and `pytest` for the tests.

- `liminal-libs` (>= 1.49.0): Liminal's own library, 0BSD under the same decision (D21); its own LICENSE.md lists what it brings in (pandas, numpy, requests and others).
- `pytest` (>= 8, MIT): the `dev` extra, for the tests only.
- The CI workflow (`.github/workflows/ci.yml`) uses GitHub's `actions/checkout@v4` and `actions/setup-python@v5`: build-time only, never shipped; their licence is UNKNOWN (to check).

The packages above are notice-only (MIT, BSD, Apache-2.0): whoever redistributes them keeps their licence and copyright notices. Nothing here ships any of them; pip installs them.

## Software and services it drives

The plugin starts and links no program: it only sends HTTPS requests, through `liminal-libs`' clients. The services below are run by their providers. Liminal ships nothing of theirs and passes on no right in their data: the user opens the J-Quants account, makes the key and accepts JPX's terms.

- J-Quants API V2 (JPX), `https://api.jquants.com`, with the user's own account and API key: [terms](https://jpx-jquants.com/en/termsofservice), [usage and licence FAQ](https://jpx-jquants.com/en/help/usage).

## Data terms

What the provider allows, as this repository states it; points marked "to confirm" come from general knowledge of the provider and are to be checked against its current terms and the user's own plan or agreement. These terms bind whoever fetches and uses the data, not this code: the code is 0BSD.

### J-Quants API V2 (JPX): Tokyo Stock Exchange daily bars and listings

Terms: [Terms and Conditions for J-Quants API Service](https://jpx-jquants.com/en/termsofservice) and the [usage and licence FAQ](https://jpx-jquants.com/en/help/usage).

Stated in this repository: J-Quants is for individual investors only: private use by individuals, no commercial, academic, institutional or corporate use, and the data itself is never to be shared in a viewable form (README.md, `apis.py`).

- **Personal use:** yes, by the individual investor who holds the account.
- **Commercial use:** no (nor academic, institutional or corporate use).
- **Redistribution:** no, in any viewable form.
- **Attribution:** not stated in this repository (to confirm).

For Liminal: store it and show it only to the person whose account or key fetched it; never to another Liminal user, a shared or hosted instance, an export, a public repository or anything commercial.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
