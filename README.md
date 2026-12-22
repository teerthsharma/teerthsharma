<h1 align="center">Teerth Sharma</h1>

<p align="center"><b>A twenty year old who likes turning maths into solid code: compilers, GPU kernels, ML infrastructure and topology.</b></p>

<p align="center">
<a href="https://teerth.dev"><b>Website</b></a> &nbsp;·&nbsp; <a href="https://teerth.blog"><b>Essays</b></a> &nbsp;·&nbsp; <a href="Teerth_Sharma_Resume.pdf"><b>Résumé (PDF)</b></a> &nbsp;·&nbsp; <a href="https://www.evilseal.si">3D portfolio</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/teerth-sharma-seal">LinkedIn</a> &nbsp;·&nbsp; <a href="https://orcid.org/0009-0005-0882-9168">ORCID</a> &nbsp;·&nbsp; <code>teerth@evilseal.si</code> &nbsp;·&nbsp; Banglore, India
</p>

<p align="center"><a href="https://github.com/sponsors/teerthsharma"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor Teerth Sharma on GitHub"></a></p>

I make systems that already run at scale use less memory, run faster, and give the same answer twice. 

<p align="center"><a href="https://github.com/pulls?q=is%3Apr+author%3Ateerthsharma+is%3Amerged+sort%3Aupdated-desc"><img src="commits.svg" alt="Sixteen upstream contributions merged in 2026, thirteen of them into production ML infrastructure"></a></p>

<p align="center"><sub><a href="https://github.com/google-deepmind/mujoco/pull/3396">mujoco #3396</a> &nbsp;·&nbsp; <a href="https://github.com/google-deepmind/mujoco_warp/pull/1541">mujoco_warp #1541</a> &nbsp;·&nbsp; <a href="https://github.com/google-deepmind/mujoco/pull/3450">mujoco #3450</a> &nbsp;·&nbsp; <a href="https://github.com/openxla/xla/pull/46539">xla #46539</a> &nbsp;·&nbsp; <a href="https://github.com/tensorflow/tensorflow/pull/124410">tensorflow #124410</a> &nbsp;·&nbsp; <a href="https://github.com/google/XNNPACK/pull/10801">XNNPACK #10801</a> &nbsp;·&nbsp; <a href="https://github.com/google/highway/pull/3244">highway #3244</a> &nbsp;·&nbsp; <a href="https://github.com/triton-lang/kernels/pull/22">kernels #22</a> &nbsp;·&nbsp; <a href="https://github.com/NVIDIA/NeMo-Relay/pull/481">NeMo-Relay #481</a> &nbsp;·&nbsp; <a href="https://github.com/NVIDIA/topograph/pull/432">topograph #432</a> &nbsp;·&nbsp; <a href="https://github.com/facebook/pyrefly/pull/4180">pyrefly #4180</a> &nbsp;·&nbsp; <a href="https://github.com/open2c/polychrom/pull/79">polychrom #79</a> &nbsp;·&nbsp; <a href="https://github.com/boykopovar/AnyPS5/pull/12609">AnyPS5 #12609</a> &nbsp;·&nbsp; <a href="https://github.com/tensorflow/tensorflow/pull/128930">tensorflow #128930</a> &nbsp;·&nbsp; <a href="https://github.com/meta/zstd/pull/4724">zstd #4724</a> &nbsp;·&nbsp; <a href="https://github.com/NVIDIA/warp/pull/2421">warp #2421</a></sub></p>

<details>
<summary><b>The sixteen, with links</b></summary>

| Merged | Change | PR |
| --- | --- | --- |
| **[MuJoCo](https://github.com/google-deepmind/mujoco)** · C/C++ | **1,281× less constraint-solver memory.** Dense adjacency and flood fill replaced by a disjoint-set forest; union-find primitives now public API. [Credited in the 3.11.0 release notes.](https://mujoco.readthedocs.io/en/3.11.0/changelog.html#version-3-11-0-july-27-2026) | [#3396](https://github.com/google-deepmind/mujoco/pull/3396) |
| **[MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp)** · Python, Warp | **1.513× faster GPU island discovery in linear memory.** Three allocation-free, CUDA-graph-capturable phases; labels bitwise-identical under reordering. 2,048 worlds, 247,308 rows, 99% CI [1.406×, 1.584×]. | [#1541](https://github.com/google-deepmind/mujoco_warp/pull/1541) |
| **[MuJoCo](https://github.com/google-deepmind/mujoco)** · C++ | **Faster model loading.** Second quadratic scan removed from convex-hull construction, cutting probes by 3V/8; every mesh checksum byte-identical. | [#3450](https://github.com/google-deepmind/mujoco/pull/3450) |
| **[XLA](https://github.com/openxla/xla)** · C++ | **Deterministic GPU reduction grouping.** Union-find merge order followed hash order, varying the blockIdx.z constraint between builds. An insertion-ordered set makes group order a function of the graph. Landed as [3d5df1d](https://github.com/openxla/xla/commit/3d5df1da699bfb63cbeedaa56f09885c7974b06e). | [#46539](https://github.com/openxla/xla/pull/46539) |
| **[TensorFlow](https://github.com/tensorflow/tensorflow)** · C++ | **Reproducible distributed training.** The collective-ordering pass used a reachability map that was never transitively closed. Rebuilt as an exact bit-matrix closure; the emitted graph is a function of the model alone. | [#124410](https://github.com/tensorflow/tensorflow/pull/124410) |
| **[XNNPACK](https://github.com/google/XNNPACK)** · C | **32 MiB lower inference workspace.** The planner reuses the arena gap ahead of the first live tensor: 6.4% off MobileNet V1 peak allocation, outputs byte-identical. | [#10801](https://github.com/google/XNNPACK/pull/10801) |
| **[Highway](https://github.com/google/highway)** · C++ SIMD | **65× cheaper perfect-hash builds.** 894M pairwise comparisons over a million keys down to 13.6M, finding exactly the same duplicates. | [#3244](https://github.com/google/highway/pull/3244) |
| **[Triton](https://github.com/triton-lang/kernels)** · Triton | **3.48× faster long-context attention.** A sparse kernel skips 81% of blocks at 4K context and lands within 1e-3 of the dense result, shipped with a benchmark runner. | [#22](https://github.com/triton-lang/kernels/pull/22) |
| **[NeMo-Relay](https://github.com/NVIDIA/NeMo-Relay)** · Rust | **Prompt-cache reuse unblocked.** The governor keyed learning on the first user message, fragmenting shared-scaffold workflows. Re-keyed on the stable scaffold: cross-process agreement 0.48 → 1.00. | [#481](https://github.com/NVIDIA/NeMo-Relay/pull/481) |
| **[topograph](https://github.com/NVIDIA/topograph)** · Helm, K8s | **Least-privilege RBAC.** Every rule gated on the selected engine and provider, dropping the ClusterRole entirely when none applies; 141/141 chart unit tests. | [#432](https://github.com/NVIDIA/topograph/pull/432) |
| **[Pyrefly](https://github.com/facebook/pyrefly)** · Rust | **Type-checker crash pinned down.** A reproducer isolating a panic past the incremental recheck budget — 208 chained components, mechanism confirmed by the maintainer. Shipped in 1.2.0 via [3e90baa](https://github.com/facebook/pyrefly/commit/3e90baa2a44754983666b1b33cd3bcfb1b0e4a94). | [#4180](https://github.com/facebook/pyrefly/pull/4180) |
| **[polychrom](https://github.com/open2c/polychrom)** · C++, Python | **Linking numbers with the right sign.** `getLinkingNumber` returned the negated Gauss linking number on every linked pair, contradicting its own docstring. Sign fixed and `free()` on `new[]` buffers replaced with `delete[]`: 11/11 pairs agree with a Gauss–Legendre double integral, up from 1/11, and valgrind's mismatched-free contexts drop from 16 to 0. | [#79](https://github.com/open2c/polychrom/pull/79) |
| **[AnyPS5](https://github.com/boykopovar/AnyPS5)** · Python | **Frame-time stalls counted once.** `trace_digest` ranked slow frames one at a time, so a stall several frames long took several lines and pushed the next stall off the list. Persistent spikes, the 0-dimensional persistence of the frame-time series under a falling threshold in one union-find pass, list each stall once with its height above the saddle that separates it from a longer one. Reviewers: 0 differences from a brute-force oracle on 60,000 random series and on all 87,381 series of length 0–8 over values 0–3; a 2,400.9 ms stall in a 167,752-event capture listed once. | [#12609](https://github.com/boykopovar/AnyPS5/pull/12609) |
| **[TensorFlow](https://github.com/tensorflow/tensorflow)** · C++ | **Combined NMS that never drops a real box.** Output was prefilled with padding at score -1.0 and sorted by score alone, so real detections below -1.0 lost their slot and ties came back in heap order. The order is now total (real before padding, then score, class, box index), with candidates packed into 64-bit heap keys: all 35,018 cases match an O(n²) oracle where master missed 10,302, and detection-like inputs run 22% faster. | [#128930](https://github.com/tensorflow/tensorflow/pull/128930) |
| **[zstd](https://github.com/meta/zstd)** · C | **The legacy dictionary trainer stops deleting the wrong segment.** The merge fixpoint tracked the absorbed entry by array slot, but each merge's rank sort could shift that slot, so `ZDICT_removeDictItem` deleted an unrelated live segment and left a duplicate. Each sort now reports the displacement and the fixpoint re-reads the slot. Over this repo's own `lib/` at 48, 96 and 192 KB, wrongful deletions go from 6 + 15 + 30 = 51 to 0; `tests/fuzzer -i3000` and `tests/zstreamtest -i1000` pass; 49/49 headers round-trip byte-identical against the 55,860 B trained dictionary. | [#4724](https://github.com/meta/zstd/pull/4724) |
| **[Warp](https://github.com/NVIDIA/warp)** · C++ | **Graph coloring no longer quadratic in connected components.** The MCS search restarted its scan for the next unvisited node from index 0 once per component, so graphs full of isolated nodes paid C scans of the visited prefix. Visited weights never move backward, so the scan now resumes at the last hit; node order and colours are unchanged. Newton's coupled VBD–MPM example, 96,848 particles: `color()` 2.36 s → 13.2 ms (179×), colour groups hash-identical; a 20,000-node test graph goes 97.6 ms → 0.15 ms. | [#2421](https://github.com/NVIDIA/warp/pull/2421) |

</details>

## Papers

- **[π₀ Does Not Lie: Caustic and Kernel-Checked Hallucination Certificates from the Topology of Answer Collapse](https://arxiv.org/abs/2612.32432)** · the paper behind [Caustic](https://github.com/teerthsharma/caustic); sole author, arXiv:2612.32432, December 2026. When a model gives different entities the same answer, that collapse alone proves a lower bound on how many answers are wrong, with no ground truth: at least `n − |π₀|` of `n` when correct answers are distinct. Formalized in Lean 4: 51 trusted statements accepted by the Lean kernel and four independent re-implementations, 16 of them certificates about DistilGPT-2, SmolLM2-135M and Qwen2.5-0.5B.
- **[Topology Is All You Need in Latent Spaces: Exact Predictive Shape from Hamiltonian Rollouts to Zeta Arithmetic](https://arxiv.org/abs/2612.32411)** · with Aman Bhardwaj, arXiv:2612.32411, December 2026. What a latent state must keep to answer a given family of future tests. On a compact state set, every continuous, minimal, exact realization into a Hausdorff latent has the same reachable topology, though its distances may differ. Lean 4 checks the core constructions and bounds. The results concern exact task sufficiency, not the performance of a trained model.

## Systems and research

<p align="center"><a href="https://github.com/teerthsharma?tab=repositories&sort=stargazers"><img src="systems.svg" alt="Selected systems and topology research projects"></a></p>

<p align="center"><sub><a href="https://github.com/teerthsharma/Alcyone-W">Alcyone-W</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/resolvent">resolvent</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/topological-ml-toolkit">topological-ml-toolkit</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/Epsilon-Hollow">Epsilon-Hollow</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/caustic">caustic</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/Aether-Lang">Aether-Lang</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/faraday">faraday</a> &nbsp;·&nbsp; <a href="https://github.com/teerthsharma/sigmoid">sigmoid</a> &nbsp;·&nbsp; <a href="https://arxiv.org/abs/2604.19792">arXiv:2604.19792</a></sub></p>

<details>
<summary><b>The nine, with links</b></summary>

- **[Alcyone-W](https://github.com/teerthsharma/Alcyone-W)** · Python, PyTorch, Lean 4. To our knowledge the first JEPA whose prediction target is topological: the basin count, H0 persistence and per-basin energy of a hidden window, computed by an exact union-find flood whose rules are proved in Lean 4 (1,818 declarations, zero `sorry`), so it needs no EMA target network and has no collapse route. 5.9M trained parameters on CMS Open Data proton-proton collisions, with a frozen Galactica-6.7B shaping the input land. Hidden-window basin count 0.945 against 0.572 for the majority class; the Galactica land cuts jet-multiplicity error 85–87% over a flat land. The pre-registered land bars were not met and a plain kinematics MLP beats it on both answerable probes; the README reports both. [Weights on Hugging Face.](https://huggingface.co/teerthsharma/Alcyone-W)
- **[resolvent](https://github.com/teerthsharma/resolvent)** · Python, PyTorch, Lean 4. One causal attention head whose three switches move it between softmax attention, unnormalized-kernel attention and the exact path product of a Markov chain; each corner is a Lean 4 theorem and the float64 code is checked against it, bitwise at the corners. 175 declarations, zero `sorry`. Read through a resolvent, `(I − gP)⁻¹` is the closed form of the S-matrix Wheeler wrote in 1937 (Phys. Rev. 52, 1107) and Heisenberg carried through the 1940s, so the hop expansion is a Born series with `γ·ρ(P) < 1` as its convergence law; the README says plainly that this reconciliation adds no measurement of its own. On S5's 120-state automaton it scores 0.8620 ± 0.0556 against a commuting-diagonal control at 0.2860 ± 0.0150, matched at 404 parameters, 5 of 5 seeds. On a chess bed it does not predict, and why its gate closes is open after all four proposed mechanisms were refuted.
- **[Topological ML Toolkit](https://github.com/teerthsharma/topological-ml-toolkit)** · Rust, Python, C++/AVX-512, CUDA. Point clouds and time series to persistence diagrams and Betti features through scikit-learn-style transformers. Four backends, one contract, checked against ripser and GUDHI.
- **[Epsilon-Hollow](https://github.com/teerthsharma/Epsilon-Hollow)** · Rust, x86-64 assembly, QEMU/UEFI, Lean 4. Research OS testing how much of a kernel can be written in safe Rust: UEFI boot, SMP bring-up, four-level paging, demand paging, scheduling and a VFS — verified under Miri, booted in QEMU on every commit. The README says first that nothing in the kernel is production-tested.
- **[Caustic](https://github.com/teerthsharma/caustic)** · Python, PyTorch. Paper: [arXiv:2612.32432](https://arxiv.org/abs/2612.32432). Detects LLM hallucinations without ground-truth labels by measuring orbit collapse — when a model's internal geometry maps distinct entities onto one answer — and turns that partition into a certified lower bound on error rate. 0.995 AUROC on collapse-type failures at sub-0.5B scale; 163 tests, CI across Python 3.10–3.12, and a [results page](https://teerth.dev/caustic/) documenting where the method does not hold.
- **[Aether-Lang](https://github.com/teerthsharma/Aether-Lang)** · Rust, Lean 4. A DSL and runtime where persistent homology is a language primitive and loops terminate on topological invariants, compiling to `no_std` binaries for bare metal. 229 tests, 52 surviving mutants, six earlier claims killed by the mutation harness and documented under *What We Got Wrong*.
- **[faraday](https://github.com/teerthsharma/faraday)** · Python. 3D dielectric electromagnetic solver whose learned reduced-order coupling operator reaches a Banach fixed point at 1.755 × 10⁻¹⁶ after a 50,000-epoch burn. The run reproduces from a checkpoint in the repo.
- **[sigmoid](https://github.com/teerthsharma/sigmoid)** · Python. Converts a trained model into a world model without retraining: activation windows to persistence barcodes, a Hilbert-series embedding, a linear coupling operator with a Banach contraction certificate when ‖T‖ < 1, and a sheaf-consistency gate that fires when an imagined trajectory leaves the calibrated manifold.
- **OpenCLAW-P2P v7.0** — co-author, [arXiv:2604.19792](https://arxiv.org/abs/2604.19792), 2026. Decentralized peer-review protocol for AI research, with resilient persistence and live verification of cited references.

</details>

## Writing

Every project gets the long version at **[teerth.blog](https://teerth.blog)**: what it is, how it was made, the maths and the Lean proofs, live three.js figures you can drag, and where it stops working.

<details>
<summary><b>The fourteen essays</b></summary>

- **[separatrix](https://teerth.blog/separatrix)** · is your top-k set real, or did floating-point rounding choose it?
- **[sigmoid](https://teerth.blog/sigmoid)** · the shape of a model's activations as a state, rolled forward with one ridge solve.
- **[resolvent](https://teerth.blog/resolvent)** · ranking a JEPA planner's candidates as a set, not one at a time.
- **[caustic](https://teerth.blog/caustic)** · when a model holds a fact and still cannot reach it.
- **[tangle](https://teerth.blog/tangle)** · a certified linking number for two cables, from one photo.
- **[planimeter](https://teerth.blog/planimeter)** · a room count read from the drawing itself, or the coordinate where it cannot say.
- **[Epsilon-Hollow](https://teerth.blog/epsilon-hollow)** · a kernel whose discrete answers come with a rounding certificate.
- **[Aether-Lang](https://teerth.blog/aether-lang)** · persistent homology as a language primitive.
- **[topological-ml-toolkit](https://teerth.blog/topological-ml-toolkit)** · persistent homology as ordinary ML features, with a certificate.
- **[nerve](https://teerth.blog/nerve)** · can an atomic descriptor see polymer knots?
- **[monodromy](https://teerth.blog/monodromy)** · testing whether a map runs backwards, one pair of points at a time.
- **[Asmodeus](https://teerth.blog/asmodeus)** · named for Laplace's demon: a softmax over eras that answers alone, and goes back to the era it needs.
- **[faraday](https://teerth.blog/faraday)** · a wall count that decides the bulk: Q = χ(D) + N_wall/2 on 132 of 132 cavity modes.
- **[Electromagnetic-Field-Data-Simulator](https://teerth.blog/em-field-simulator)** · the Faraday tensor from sampled fields, summarised as a graph.

</details>

## Range

<p align="center"><a href="https://github.com/teerthsharma?tab=repositories"><img src="languages.svg" alt="Language distribution across source repositories, by bytes, live from the GitHub API"></a></p>

<sub>Bytes across source repositories, refreshed weekly by <a href=".github/workflows/languages.yml">a scheduled Action</a>. It measures what I write here, not what I land upstream — the C and C++ work above lives in other people's trees.</sub>

```text
Systems   GPU kernels, compilers, runtimes, operating systems, Linux, QEMU/UEFI, profiling, Docker, CI/CD
ML        PyTorch, JAX, TensorFlow, scikit-learn, sparse attention, inference optimisation, persistent homology
```

**Open to** investments and collaborations that put persistent homology into a real training or inference pipeline.
