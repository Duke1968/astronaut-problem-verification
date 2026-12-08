# Astronaut problem: exact data and verification

Companion verification material for **Sharp Geometric Bounds for the Astronaut Problem**, by **Donglei Du**, Faculty of Management, University of New Brunswick.

The versioned archive contains every exact input, Python checker, directed interval output, and checksum needed to reproduce the manuscript's numerical certificates. The mathematical proofs in the manuscript establish the continuous geometric premises. The programs certify the resulting finite expressions; they do not establish geometric realizability independently of those proofs.

## Download and reproduce

Download [Astronaut_Verification_2026_12_08.zip](Astronaut_Verification_2026_12_08.zip?raw=true). Its SHA-256 digest is:

```text
b1cf054ac50be248db58a76e1c0c25e9f1e544294f562e569a2d2469b18d8578
```

Extract the archive, enter `Astronaut_Verification_2026_12_08`, and run:

```sh
python3 anc/verify_all.py
```

Only the Python standard library is required. The release was tested with Python 3.12.16. Keep assertions enabled: do not use `python -O`. No optimizer, third-party package, network access, or external data is required. The lower and upper checks can each take several minutes.

Successful execution reports `PASS` for the common lower bound, common upper bound, relaxation witness, frequency estimate, mixing constants, and all manuscript endpoint roundings. See [verification_summary.json](verification_summary.json) for the full directed enclosures from the release run.

Before rerunning, verify the archive's supplied files from its extracted root:

```sh
sha256sum -c SHA256SUMS
```

On macOS, use `shasum -a 256 -c SHA256SUMS`. The inner `anc/SHA256SUMS` uses paths relative to `anc/`. Verification regenerates output files, whose runtime fields can change even when the numerical enclosures are identical.

## Certified statements

For the common deterministic route, the scaled limit exists and satisfies

$$
2.72931660853\le C_{\mathrm{com}}<2.74194575625.
$$

For independent draws from a common route law,

$$
\pi^2/4\le\liminf_{r\downarrow0}rV_{\mathrm{mix}}(r)
\le\limsup_{r\downarrow0}rV_{\mathrm{mix}}(r)<2.74194575625,
$$

and

$$
\liminf_{r\downarrow0}\bigl(V_{\mathrm{mix}}(r)-\pi^2/(4r)\bigr)
\ge0.0260730017505.
$$

The finite-radius correction is

$$
V_{\mathrm{mix}}(r)\ge
\frac{\pi^2(1+\cos r)^2}{16\sin r}+0.0249,
\qquad 0 < r\le10^{-5}.
$$

The continuous state/rate relaxation satisfies

$$
2.72931660853\le C_{\mathrm{sr}}<2.72948285414,
\qquad C_{\mathrm{sr}}\le C_{\mathrm{com}}.
$$

The relaxation upper bound is not a geometric construction. The independent-route leading limit and a strict improvement of its leading lower coefficient remain open. The qualitative zero-defect theorem does not supply a finite linear stability constant or another numerical endpoint.

## Archive layout and supported checks

| Directory | Content |
|---|---|
| `anc/common_lower/` | Exact continuous dual certificate with the two proved state-concavity cut families |
| `anc/common_upper/` | Four-pattern asymmetric shared-completion construction, its schedule, and interval geometry |
| `anc/relaxation/` | Relaxed history, all-radius interpolation, and fully charged continuation |
| `anc/frequency/` | Universal additive constant and finite-radius correction |
| `anc/theory/` | Exact-rational mixing and concentrated-law checks |

The lower checker rejects unsupported cut families, including at zero multiplier. Arithmetic and geometric helper modules are libraries; the supported entry points are the driver above and the component commands in `anc/README.txt`.

The two `draw_*.py` scripts are optional illustration generators. They are not imported by verification and require NumPy and Matplotlib only if run separately.

## Citation and version identification

Please cite the manuscript and identify the exact Git commit used for reproduction. The manuscript's data-availability statement points to the committed revision of this repository. Author metadata is provided in [CITATION.cff](CITATION.cff).

This repository contains verification material, rather than a new optimization run or a claim that the supplied construction is optimal within its family.
