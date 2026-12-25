# RI-RS RPA with k-points: forces against finite differences

Inputs and outputs for a CP2K pull request (`&RI_RS_RPA` with k-points). All runs use RUN_TYPE DEBUG: CP2K moves an atom by ±DX, computes -dE/dx from the two energies (numerical force) and compares it with the analytical force. Both CP2K versions start from the same CP2K master (commit 0dd4b19); `pull_request` has the corrections in addition.

Polyacetylene (C₂H₂ per cell) is computed as a chain (periodic in x), as a slab (periodic in x and y) and as a crystal, PBE orbitals, ccGRB-Q basis set, automatic RI basis set. LiH is an all-electron calculation.

## All test cases (forces in Ha/bohr)

| system | atom, direction | current master, numerical | current master, analytical | difference | pull request, numerical | pull request, analytical | difference |
|---|---|---|---|---|---|---|---|
| polyacetylene chain, 3 k points | 4 x | 0.013991 | 0.028574 | 1.5e-02 | -0.002039 | -0.002046 | 6.9e-06 |
| polyacetylene chain, 4 k points | 4 x | -0.275018 | 0.024332 | 3.0e-01 | -0.002013 | -0.002038 | 2.5e-05 |
| polyacetylene chain, 5 k points | 4 x | -0.149842 | 0.024390 | 1.7e-01 | -0.002112 | -0.002163 | 5.0e-05 |
| polyacetylene chain, 5 k points | 4 y | 0.103177 | 0.002294 | 1.0e-01 | 0.000972 | 0.000998 | 2.6e-05 |
| polyacetylene chain, 6 k points | 4 x | -0.039880 | 0.026235 | 6.6e-02 | -0.002208 | -0.002214 | 6.7e-06 |
| polyacetylene slab, 4×1 | 4 x | -0.005205 | -0.003745 | 1.5e-03 | -0.002010 | -0.002009 | 7.0e-07 |
| polyacetylene slab, 5×3 | 4 x | -0.002297 | -0.002274 | 2.2e-05 | -0.002140 | -0.002140 | 4.8e-07 |
| polyacetylene crystal, 4×1×1 | 4 x | 0.004580 | -0.001678 | 6.3e-03 | -0.001985 | -0.001985 | 2.4e-07 |
| polyacetylene crystal, 5×1×1 | 4 x | -0.002219 | -0.002263 | 4.4e-05 | -0.002118 | -0.002117 | 8.5e-07 |
| polyacetylene crystal, 5×1×1 | 4 y | 0.000347 | 0.000090 | 2.6e-04 | 0.000201 | 0.000216 | 1.6e-05 |
| polyacetylene crystal, 6×1×1 | 4 x | -0.002889 | -0.002428 | 4.6e-04 | -0.002180 | -0.002179 | 1.7e-06 |
| all-electron LiH, 4×3×1, H | 2 x | -0.004909 | -0.004909 | 1.0e-08 | -0.005210 | -0.005210 | 0.0e+00 |
| all-electron LiH, 4×3×1, H | 2 y | -0.002413 | -0.002413 | 1.0e-08 | -0.002648 | -0.002648 | 1.0e-08 |
| all-electron LiH, 4×3×1, H | 2 z | -0.000436 | -0.000436 | 1.0e-08 | -0.000457 | -0.000457 | 0.0e+00 |
| all-electron LiH, 4×3×1, Li | 1 x | 0.004904 | 0.004904 | 1.1e-07 | 0.005205 | 0.005205 | 1.0e-07 |
| all-electron LiH, 4×3×1, Li | 1 y | 0.002412 | 0.002413 | 2.4e-07 | 0.002648 | 0.002648 | 2.3e-07 |
| all-electron LiH, 4×3×1, Li | 1 z | 0.000433 | 0.000432 | 8.0e-08 | 0.000453 | 0.000453 | 7.0e-08 |

LiH, stress (`pv_virial`, component with the largest difference, Ha): current master -0.100466 numerical, -0.100466 analytical, difference 9.8e-08; pull request -0.104870, -0.104870, 9.4e-08.

## Convergence with the k mesh (`k_mesh/`)

RPA total energy (Ha) of an H₂ crystal and an H₂ slab. With the current master, even k meshes use a shifted q mesh; with the pull request, the q mesh always contains q = 0. Even meshes now follow the odd ones; for the slab they converge more slowly than before, for the crystal as before. The small shift of all energies comes from the changed charge correction with the tiny RI basis of this test.

| system | k mesh | current master | pull request |
|---|---|---|---|
| H₂ crystal | 4×4×4 | -0.9385828016 | -0.9380871386 |
| H₂ crystal | 5×5×5 | -0.9384684183 | -0.9382756644 |
| H₂ crystal | 6×6×6 | -0.9390398388 | -0.9384535464 |
| H₂ crystal | 7×7×7 | -0.9387942323 | -0.9386015614 |
| H₂ crystal | 8×8×8 | -0.9392568872 | -0.9387223318 |
| H₂ crystal | 9×9×9 | -0.9390138769 | -0.9388212853 |
| H₂ crystal | 10×10×10 | -0.9393866131 | -0.9389032622 |
| H₂ crystal | 12×12×12 | -0.9394729545 | -0.9390303185 |
| H₂ slab | 4×4 | -0.9379827238 | -0.9370229730 |
| H₂ slab | 5×5 | -0.9374461294 | -0.9373298364 |
| H₂ slab | 6×6 | -0.9378630628 | -0.9374724527 |
| H₂ slab | 7×7 | -0.9376651584 | -0.9375490013 |
| H₂ slab | 8×8 | -0.9378441698 | -0.9375943261 |
| H₂ slab | 9×9 | -0.9377392053 | -0.9376231396 |
| H₂ slab | 10×10 | -0.9378329460 | -0.9376424044 |
| H₂ slab | 12×12 | -0.9378259917 | -0.9376654130 |

## Convergence with the number of RI functions (`ri_convergence/`)

Five H₂ regtests with the old and the new charge correction; the folder name is the number of RI functions per basis function. G₀W₀: direct gap in eV; RPA: total energy in Ha. With very few RI functions the two corrections differ, with more RI functions they give the same result. (The slab, test 23, has only s-type RI functions and a grid that is too small for RS_AO_RATIO 20: its values are not meaningful.)

| test | RI functions per basis function | old correction | new correction |
|---|---|---|---|
| 02_RIRS_RPA_PBE_periodic_H2_odd_k | ri3 | -0.9409535965 | -0.9409153195 |
| 02_RIRS_RPA_PBE_periodic_H2_odd_k | ri5 | -0.9373728192 | -0.9373628194 |
| 02_RIRS_RPA_PBE_periodic_H2_odd_k | ri8 | -0.9362480253 | -0.9362469827 |
| 02_RIRS_RPA_PBE_periodic_H2_odd_k | ri12 | -0.9362535849 | -0.9362524852 |
| 03_RIRS_RPA_PBE_periodic_H2_all_electron | ri3 | -1.1915002708 | -1.1914248597 |
| 03_RIRS_RPA_PBE_periodic_H2_all_electron | ri5 | -1.1935021708 | -1.1934776912 |
| 03_RIRS_RPA_PBE_periodic_H2_all_electron | ri8 | -1.1942953198 | -1.1942941889 |
| 03_RIRS_RPA_PBE_periodic_H2_all_electron | ri12 | -1.1944282744 | -1.1944273122 |
| 11_RIRS_G0W0_PBE_periodic_H2_odd_k | ri3 | 33.660 | 33.691 |
| 11_RIRS_G0W0_PBE_periodic_H2_odd_k | ri5 | 33.599 | 33.611 |
| 11_RIRS_G0W0_PBE_periodic_H2_odd_k | ri8 | 33.572 | 33.573 |
| 11_RIRS_G0W0_PBE_periodic_H2_odd_k | ri12 | 33.572 | 33.573 |
| 17_RIRS_G0W0_PBE_periodic_H2_all_electron | ri3 | 19.534 | 19.608 |
| 17_RIRS_G0W0_PBE_periodic_H2_all_electron | ri5 | 19.648 | 19.626 |
| 17_RIRS_G0W0_PBE_periodic_H2_all_electron | ri8 | 19.623 | 19.623 |
| 17_RIRS_G0W0_PBE_periodic_H2_all_electron | ri12 | 19.623 | 19.625 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri3 | 1580.285 | 1630.042 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri5 | 13.294 | 13.306 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri5_rs60 | 23.077 | 23.071 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri5_rs120 | 23.013 | 23.008 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri5_rs200 | 22.715 | 22.709 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri8 | -11.249 | -32.440 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri8_rs60 | 23.740 | 23.720 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri8_rs120 | 23.769 | 23.748 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri8_rs200 | 23.781 | 23.759 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri12 | 107.577 | 106.768 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri12_rs60 | 23.605 | 23.607 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri12_rs120 | 23.693 | 23.696 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri12_rs200 | 23.726 | 23.728 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri20_rs60 | 23.589 | 23.588 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri20_rs120 | 23.577 | 23.577 |
| 23_RIRS_G0W0_PBE_2D_AUTO_RI_H2_pool_lmax_0 | ri20_rs200 | 23.706 | 23.749 |

## G₀W₀ gaps (`gw_gaps/`)

The same correction is used in G₀W₀. Direct G₀W₀<span>@</span>PBE gaps (eV) with the old and the new correction of the charge. LiF and MgO: aug-TZVP-MOLOPT-GTH basis sets; MoS₂: aug-SZV-MOLOPT-GTH; hBN: aug-DZVP-MOLOPT-GTH. The monolayers are periodic in x and y and were computed with a CP2K version that also contains other open pull requests.

| system | k mesh | RI functions | old correction | new correction |
|---|---|---|---|---|
| LiF | 10×10×10 | 255 | 13.731 | 13.732 |
| MgO | 10×10×10 | 265 | 7.404 | 7.404 |
| MoS₂ monolayer | 6×6 | 157 | 2.440 | 2.439 |
| MoS₂ monolayer | 9×9 | 157 | 2.438 | 2.437 |
| MoS₂ monolayer | 12×12 | 157 | 2.439 | 2.438 |
| MoS₂ monolayer | 18×18 | 157 | 2.440 | 2.438 |
| MoS₂ monolayer | 6×6 | 208 | 2.437 | 2.438 |
| MoS₂ monolayer | 12×12 | 208 | 2.436 | 2.437 |
| hBN monolayer | 6×6 | 132 | 7.438 | 7.434 |
| hBN monolayer | 9×9 | 132 | 7.452 | 7.448 |
| hBN monolayer | 12×12 | 132 | 7.457 | 7.453 |
| hBN monolayer | 18×18 | 132 | 7.460 | 7.456 |
| hBN monolayer | 6×6 | 178 | 7.430 | 7.437 |
| hBN monolayer | 12×12 | 178 | 7.447 | 7.455 |
