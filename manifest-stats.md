## Manifest status

![ops](https://img.shields.io/badge/ops-237-blue) ![implemented](https://img.shields.io/badge/implemented-232%20%2F%20237%20%2898%25%29-brightgreen) ![spec--only](https://img.shields.io/badge/spec--only-5-orange)

### Per-family coverage

| Family | Implemented | Spec-only | Total | Progress | Workloads |
| --- | ---: | ---: | ---: | --- | ---: |
| `attention` | 14 | 1 | 15 | `█████████░` 93% | 78 |
| `attention_indexing` | 2 | 0 | 2 | `██████████` 100% | 5 |
| `convolution` | 14 | 0 | 14 | `██████████` 100% | 187 |
| `elementwise` | 79 | 0 | 79 | `██████████` 100% | 166 |
| `gemm` | 21 | 0 | 21 | `██████████` 100% | 221 |
| `linear_attention` | 12 | 0 | 12 | `██████████` 100% | 69 |
| `mamba` | 7 | 0 | 7 | `██████████` 100% | 29 |
| `moe` | 7 | 4 | 11 | `██████░░░░` 64% | 58 |
| `normalization` | 22 | 0 | 22 | `██████████` 100% | 121 |
| `pool` | 12 | 0 | 12 | `██████████` 100% | 36 |
| `position_encoding` | 6 | 0 | 6 | `██████████` 100% | 13 |
| `quantization` | 2 | 0 | 2 | `██████████` 100% | 6 |
| `reduction` | 24 | 0 | 24 | `██████████` 100% | 76 |
| `regularization` | 1 | 0 | 1 | `██████████` 100% | 2 |
| `scan` | 3 | 0 | 3 | `██████████` 100% | 6 |
| `sequence_modeling` | 5 | 0 | 5 | `██████████` 100% | 15 |
| `spectral` | 1 | 0 | 1 | `██████████` 100% | 3 |

### Spec coverage

| Field | Coverage |
| --- | ---: |
| `ref_api` | 237 / 237 (100%) |
| `roofline` (func or flops+bytes) | 236 / 237 (100%) |
| `source.kernel_map` | 0 / 237 (0%) |
| `source.bench_manifest_driven` | 211 / 237 (89%) |

**Workloads:** 1091 total — 4.70 per implemented op.

### Conformance gaps

- Implemented ops without `kernel_map`: **232**
- Implemented ops without `roofline`: **1**
- Implemented ops without `source.bench_manifest_driven`: **21**
- Implemented ops with fewer than two workloads: **3**

<details><summary>Spec-only ops (5)</summary>

| | | |
| --- | --- | --- |
| `GroupedQueryAttentionDenseFwdOp` | `MoeExpertMLPFwdOp` | `MoeGroupedGemmFwdOp` |
| `MoePostPermuteFwdOp` | `MoePrePermuteFwdOp` |  |

</details>
