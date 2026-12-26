# Exact Crest-Factor Minimization for Eight Equal-Amplitude Harmonics in Lean

For the normalized signal $u(t)=\frac{1}{\sqrt{16}}\sum_{j=1}^{8}\sin(2\pi jt+\phi_j)$, the minimum absolute peak over all real phases is exactly $m/\sqrt{16}$, approximately **0.6986711498**. The minimum crest factor is exactly $2m/\sqrt{16}$, approximately **1.3973422996**. The minima are attained, and the RMS is $1/2$ (decimal $0.5$) for every phase vector. Here $m$, approximately **2.79468459925849**, is the unscaled peak and the last coordinate of the unique root defined below.

## Exact value and minimizing phases

Let $q=(c,s,z,m)$ be the unique solution of the following polynomial system in the specified open box, with $c,s,z\in\mathbb R^8$ and $m\in\mathbb R$. Each coordinate must differ from its center by less than $111/10000000$. The table gives the exact rational centers for $c,s,z$, and the center for $m$ is exactly $2.79468459925849$. Row $j$ gives the center of the cosine and sine of relative phase $j$ and the center, chart, and sign of contact $j$.

| $j$ | Center of $c_j$ | Center of $s_j$ | Center of $z_j$ | Contact chart | Contact sign |
| ---: | ---: | ---: | ---: | --- | :---: |
| 1 | 1 | 0 | 0.06966125056317 | Primary | − |
| 2 | 0.50029413585954 | 0.86585551775372 | 0.58446252704467 | Primary | + |
| 3 | −0.82322536311776 | −0.56771471842787 | 0.59381164062372 | Reciprocal | + |
| 4 | −0.32532976237913 | −0.94560062696169 | 0.32673190395666 | Reciprocal | − |
| 5 | −0.87219733084623 | −0.48915418434755 | 0.09177503380084 | Reciprocal | + |
| 6 | −0.99011597372107 | 0.14025105554816 | −0.32139911844293 | Reciprocal | + |
| 7 | 0.89850728803789 | −0.43895860094409 | −0.67809041381531 | Reciprocal | − |
| 8 | −0.92212315319684 | −0.38689648530106 | −0.19199448511703 | Primary | + |

The phase equations are $c_1=1$, $s_1=0$, and $c_j^2+s_j^2=1$ for $j=1,\ldots,8$. For the contact equations, take $h=z_k$ at contact $k$ and put $D=1+h^2$ and $V=2h$. Take $U=1-h^2$ in the primary chart $x=2\arctan h$ and $U=h^2-1$ in the reciprocal chart $x=\pi-2\arctan h$. Define $A_j+iB_j=(U+iV)^j$ and

$$
Q=\sum_{j=1}^{8}(c_jB_j+s_jA_j)D^{8-j},\qquad
R=\sum_{j=1}^{8}j(c_jA_j-s_jB_j)D^{8-j}.
$$

At contact $k$, impose $Q=\sigma_k m D^8$ and $R=0$, where $\sigma_k$ is the sign in row $k$. Lean certifies that each coordinate of the root differs from its center by at most $10^{-10}$. It also certifies strict error bounds of $10^{-10}$ for the displayed normalized peak and $2\cdot 10^{-10}$ for the displayed crest factor.

For $j=1,\ldots,8$, let $\delta_j=\phi_j-j\phi_1$. A phase vector minimizes the peak and crest factor exactly when there are common signs $\varepsilon,\eta\in\{-1,1\}$ with

$$
(\cos\delta_j,\sin\delta_j)=(\varepsilon^{j-1}c_j,\varepsilon^{j-1}\eta s_j)
\qquad\text{for every }j.
$$

These are four distinct relative phase vectors modulo $2\pi$. Changing $\varepsilon$ reverses the signal's sign. Changing $\eta$ reverses both time and the signal's sign. The first phase is arbitrary, corresponding to a shift of time.

The submitted verification records date the completed audit of this source to `2026-12-24T18:38:43+00:00` (UTC). A local replay confirmed both declarations at `2026-12-26T13:31:23+00:00` (UTC).

## Lean results

`CFM.Eight.caseA` proves the exact minimum, attainment, RMS, feasibility, and classification of all minimizing phases. `CFM.Eight.optimal_decimals` proves strict intervals for the normalized peak and crest factor. The full elaborated statements and transitive axiom lists are recorded in the [verification result](verification/result.json). Both use `Classical.choice`, `Quot.sound`, and `propext`.

```lean
CFM.Eight.caseA : ∃ q,
  CFM.Eight.InBox q ∧
    CFM.Eight.TightBox q ∧
      CFM.Eight.IsZero q ∧
        (∀ (r : CFM.Eight.Point), CFM.Eight.InBox r ∧ CFM.Eight.IsZero r → r = q) ∧
          (∀ (x : ℝ), |CFM.Eight.waveOf q.c q.s x| ≤ q.m) ∧
            CFM.Eight.optimalPeak = q.m / √16 ∧
              CFM.Eight.optimalCrestFactor = 2 * (q.m / √16) ∧
                (∃ φ, CFM.Eight.peak φ = q.m / √16) ∧
                  ∀ (φ : Fin 8 → ℝ),
                    (∃ t ∈ Set.Icc 0 1, |CFM.Eight.unitWave φ t| = CFM.Eight.peak φ) ∧
                      q.m / √16 ≤ CFM.Eight.peak φ ∧
                        (CFM.Eight.peak φ = q.m / √16 ↔ CFM.Eight.Orbit q (CFM.Eight.rel φ)) ∧
                          CFM.Eight.rms φ = 1 / 2 ∧ CFM.Eight.crestFactor φ = 2 * CFM.Eight.peak φ
```

```lean
CFM.Eight.optimal_decimals : (0.6986711497 < CFM.Eight.optimalPeak ∧ CFM.Eight.optimalPeak < 0.6986711499) ∧
  1.3973422994 < CFM.Eight.optimalCrestFactor ∧ CFM.Eight.optimalCrestFactor < 1.3973422998
```

## Reproduce

On Linux, install Git, Bash, Python 3.11 or later, and [Elan](https://lean-lang.org/install/manual/). Clone this repository, check out `proof-v1`, and run `bash verify.sh` from the repository root. Allow about 15 GB of disk and 12 GB of memory. The first run requires internet access to obtain the pinned Lean 4.37.1 toolchain, the Mathlib v4.37.1 dependencies, and the official Mathlib build cache.

The verifier checks the source checksums and dependency revisions, elaborates the proof with zero warnings, and compares both statements and transitive axiom lists with the recorded results. It writes logs and a commit-bound receipt under `verification-run/`. The [Lean source](Research/Claim/Main.lean) contains the exact rational certificates and checks them during elaboration. See the [replication notes](Research/Claim/REPLICATION.md) for the proof structure and offline replay.

## Citation and license

Use [CITATION.cff](CITATION.cff) for attribution and see [LICENSE](LICENSE) for Apache-2.0 terms. The Lean source credits Keaton Coletti and Pawel Kalczynski for the six-harmonic lemmas adapted through the seven-harmonic proof. [Six-harmonic proof](https://github.com/csuf-dr-k/six-harmonic-crest-factor-lean/blob/a382e7170585f480e7d329bc18110cb73b0b74bb/MathResearch/CFM6/Proof.lean) · [Seven-harmonic proof](https://github.com/csuf-dr-k/seven-harmonic-crest-factor-lean/blob/18d3c00b6d04c873f8555e358ef1bb30960c0dd0/Research/Claim/Main.lean)
