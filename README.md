# Same-Number Citation Swaps

This repository hosts a portable Git mirror of the v1.0.0 reproducibility artifact for *Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge*. The 205 archived files include saved model outputs, citation judgments, analysis scripts, the verification manifest, and the authors’ attribution and license notices. [Paper on arXiv](https://arxiv.org/abs/2610.08675) · [Original ZIP on Zenodo](https://doi.org/10.5281/zenodo.23178217)

## Download and verify

[Download the Git bundle](https://github.com/xch3177-publicrepo/same-number-citation-swaps/raw/refs/heads/main/same-number-citation-swaps.bundle). In the folder where you saved it, run:

```sh
git clone ./same-number-citation-swaps.bundle citation-swaps-v1
cd citation-swaps-v1
python3 -B artifact/verify_release.py
```

The clone contains the browsable files in `artifact/` and the original Zenodo ZIP in `downloads/`. The verifier checks the files and reproduces the saved analyses offline with Python 3.10 or later. See `artifact/README.md` for the mapping to the paper's tables and figures. Attribution and licenses are in `artifact/AUTHORS.json` and `artifact/LICENSE.md`.

| Item | Verification value |
| --- | --- |
| Git commit inside the bundle | `49e5ba82b77ff9fcdc07430d9645c045982c2532` |
| Git bundle SHA-256 | `a0c307e8d817a6336b2ed165c35ad65fd7c4bdf6985d933d3e94d4af16d053a2` |
| Original Zenodo ZIP SHA-256 | `aa25ae2423c503477e4beb9fd71ddc99706727689121648c8268fa917accdbb2` |
