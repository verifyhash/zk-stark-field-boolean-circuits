# ZK-STARK Prime-Field Zero-NOT Boolean Circuits (Mersenne-31, BabyBear, KoalaBear, Goldilocks)

Twenty verified, zero-NOT, zero-dead-gate straight-line Boolean circuits over `{AND, XOR, XNOR}` implementing canonical modular arithmetic for the four flagship prime fields used across modern ZK-STARK provers and zkVMs (**Mersenne-31**, **BabyBear**, **KoalaBear**, and **Goldilocks**), targeting garbled-circuit / MPC / FHE bridging and formal verification.

## Summary of Verified Circuits

All 20 circuits operate strictly over `{AND, XOR, XNOR}` with `0` NOT gates and `0` dead gates, pairing a compact `min_and` design with a low-depth `min_ad` design for every operation:

- **Mersenne-31 (`p = 2^31 - 1`, Circle STARKs / Stwo / Plonky3):**
  - `m31_modadd` / `m31_modsub` (`62 -> 31` bits): **`91` AND** (`min_and`) / **`AD = 7`, `GD = 17`–`18`** (`min_ad`, `246` AND).
  - `m31_modsqr` (`31 -> 31` bits, 465-AND squarer): **`1,104` AND** (`min_and`) / **`AD = 13`, `GD = 34`** (`min_ad`, `1,207` AND — a `7.31x` AND-depth reduction within this release).
  - `m31_modmul` (`62 -> 31` bits, circular Wallace + parallel `0x7FFFFFFF -> 0` canonicalization): **`1,825` AND** (`min_and`) / **`AD = 14`, `GD = 40`** (`min_ad`, `2,168` AND — a `6.86x` AND-depth reduction within this release).
- **BabyBear (`p = 2^31 - 2^27 + 1`, RISC Zero / SP1 / Plonky3):**
  - `babybear_modadd` (`62 -> 31` bits): **`92` AND** (`min_and`) / **`AD = 7`, `GD = 16`** (`min_ad`).
  - `babybear_modmul` (`62 -> 31` bits): **`2,097` AND** (`min_and`) / **`AD = 29`, `GD = 72`** (`min_ad`, `5.34x` shallower AD).
- **KoalaBear (`p = 2^31 - 2^24 + 1`, Plonky3 / OpenVM):**
  - `koalabear_modadd` (`62 -> 31` bits): **`92` AND** (`min_and`) / **`AD = 7`, `GD = 16`** (`min_ad`).
  - `koalabear_modmul` (`62 -> 31` bits): **`2,052` AND** (`min_and`) / **`AD = 28`, `GD = 69`** (`min_ad`, `5.54x` shallower AD).
- **Goldilocks (`p = 2^64 - 2^32 + 1`, Plonky2 / Starky / Miden):**
  - `goldilocks_modadd` (`128 -> 64` bits): **`191` AND** (`min_and`) / **`AD = 9`, `GD = 19`** (`min_ad`).
  - `goldilocks_modmul` (`128 -> 64` bits): **`6,220` AND** (`min_and`, 2-level Karatsuba + 3-limb Solinas reduction) / **`AD = 28`, `GD = 65`** (`min_ad`, direct-folded 64x64 Solinas Wallace — an `8.11x` AND-depth reduction within this release).

## Complete Circuit Table

All metrics below are computed directly from `circuits/index.json`:

| Circuit | Field | I/O Bits | Profile | `#AND` | `AD` | Total Gates | `#XOR` | `#XNOR` | `#NOT` | `GD` | Verification |
| --- | :---: | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `m31_modadd_min_and` | `m31` | `62 -> 31` | `min_and` | **`91`** | **`65`** | `304` | `213` | `0` | `0` | `187` | 4160 vecs |
| `m31_modadd_min_ad` | `m31` | `62 -> 31` | `min_ad` | **`246`** | **`7`** | `536` | `290` | `0` | `0` | `17` | 4160 vecs |
| `m31_modsub_min_and` | `m31` | `62 -> 31` | `min_and` | **`91`** | **`65`** | `336` | `153` | `92` | `0` | `188` | 4160 vecs |
| `m31_modsub_min_ad` | `m31` | `62 -> 31` | `min_ad` | **`246`** | **`7`** | `599` | `289` | `64` | `0` | `18` | 4160 vecs |
| `m31_modsqr_min_and` | `m31` | `31 -> 31` | `min_and` | **`1,104`** | **`95`** | `3,165` | `2,061` | `0` | `0` | `277` | 8200 vecs |
| `m31_modsqr_min_ad` | `m31` | `31 -> 31` | `min_ad` | **`1,207`** | **`13`** | `3,295` | `2,088` | `0` | `0` | `34` | 8200 vecs |
| `m31_modmul_min_and` | `m31` | `62 -> 31` | `min_and` | **`1,825`** | **`96`** | `5,504` | `3,629` | `50` | `0` | `283` | 4160 vecs |
| `m31_modmul_min_ad` | `m31` | `62 -> 31` | `min_ad` | **`2,168`** | **`14`** | `6,116` | `3,948` | `0` | `0` | `40` | 4160 vecs |
| `babybear_modadd_min_and` | `babybear` | `62 -> 31` | `min_and` | **`92`** | **`33`** | `364` | `192` | `80` | `0` | `98` | 4160 vecs |
| `babybear_modadd_min_ad` | `babybear` | `62 -> 31` | `min_ad` | **`324`** | **`7`** | `731` | `330` | `77` | `0` | `16` | 4160 vecs |
| `babybear_modmul_min_and` | `babybear` | `62 -> 31` | `min_and` | **`2,097`** | **`155`** | `6,813` | `4,308` | `408` | `0` | `476` | 4160 vecs |
| `babybear_modmul_min_ad` | `babybear` | `62 -> 31` | `min_ad` | **`4,139`** | **`29`** | `14,915` | `9,673` | `1,103` | `0` | `72` | 4160 vecs |
| `koalabear_modadd_min_and` | `koalabear` | `62 -> 31` | `min_and` | **`92`** | **`33`** | `361` | `198` | `71` | `0` | `98` | 4160 vecs |
| `koalabear_modadd_min_ad` | `koalabear` | `62 -> 31` | `min_ad` | **`322`** | **`7`** | `720` | `330` | `68` | `0` | `16` | 4160 vecs |
| `koalabear_modmul_min_and` | `koalabear` | `62 -> 31` | `min_and` | **`2,052`** | **`155`** | `6,603` | `4,171` | `380` | `0` | `474` | 4160 vecs |
| `koalabear_modmul_min_ad` | `koalabear` | `62 -> 31` | `min_ad` | **`3,612`** | **`28`** | `12,444` | `7,865` | `967` | `0` | `69` | 4160 vecs |
| `goldilocks_modadd_min_and` | `goldilocks` | `128 -> 64` | `min_and` | **`191`** | **`66`** | `732` | `446` | `95` | `0` | `197` | 2112 vecs |
| `goldilocks_modadd_min_ad` | `goldilocks` | `128 -> 64` | `min_ad` | **`806`** | **`9`** | `1,657` | `759` | `92` | `0` | `19` | 2112 vecs |
| `goldilocks_modmul_min_and` | `goldilocks` | `128 -> 64` | `min_and` | **`6,220`** | **`227`** | `19,737` | `12,874` | `643` | `0` | `688` | 2112 vecs |
| `goldilocks_modmul_min_ad` | `goldilocks` | `128 -> 64` | `min_ad` | **`11,058`** | **`28`** | `35,646` | `22,958` | `1,630` | `0` | `65` | 2112 vecs |

> **Bit-ordering convention:** Every input and output field element is encoded as an unsigned little-endian (LSB-first) canonical integer in `[0, p - 1]`. Binary operations concatenate `a[0..w-1] || b[0..w-1]` -> `c[0..w-1]`.

## Algebraic Constructions

> **Scope and attribution note:** The circuits below instantiate well-known arithmetic techniques—Mersenne end-around-carry reduction, Solinas generalized-Mersenne reduction (Solinas 1999), recursive Karatsuba multiplication (1962), dedicated binary squaring, Wallace carry-save trees (1964), Sklansky parallel-prefix adders (1960), and canonical signed-digit / NAF constant folding (Reitwiesner 1960)—as concrete, self-contained zero-NOT straight-line Boolean netlists over `{AND, XOR, XNOR}`. Our contribution is the concrete verified 20-circuit netlist suite and `(AND, AD, Gates, GD)` trade-off frontier across all four ZK-STARK prime fields.

1. **Mersenne-31 Circular Wallace + Zero-AD-Overhead Canonicalization (`p = 2^31 - 1`):**
   - Because `2^31 ≡ +1 (mod p)`, every upper partial product wraps directly to `(i + j) mod 31` in a circular 31-bit Wallace tree (every carry out of bit 30 wraps to bit 0).
   - For `min_ad`, canonicalizing `0x7FFFFFFF -> 0` runs completely in parallel with the final Sklansky adder (`all1_0 = AND(U ^ V)` for `c0 = 0`, `all1_1 = AND(U & V)` for `c0 = 1`, `is_all1 = mux(c0, all1_1, all1_0)`, `out = s ^ is_all1`), eliminating all 5 levels of post-adder canonicalization depth to reach `AD = 7` (`ModAdd`/`ModSub`), `AD = 13` (`ModSqr`), and `AD = 14` (`ModMul`).
2. **BabyBear (`2^31 - 2^27 + 1`) and KoalaBear (`2^31 - 2^24 + 1`) Sparse Reduction:**
   - Uses minimal signed-NAF residues of `2^k mod p` (`k = 31..61`), pairing 16+15 Karatsuba (`min_and`) and direct-folded partial-product Wallace trees + parallel multi-multiple subtraction (`min_ad`: `AD = 29` / `28`).
3. **Goldilocks (`2^64 - 2^32 + 1`) 3-Limb Solinas Reduction:**
   - Exploits `2^64 ≡ 2^32 - 1` and `2^96 ≡ -1 (mod p)` directly on 2-level recursive Karatsuba products (`min_and`: `6,220` AND) and on all 64x64 partial products at `AD = 1` (`min_ad`: `AD = 28`, `GD = 65`).

## Verification

Run the standalone, zero-dependency verifier:

```bash
python3 verify_zk_fields.py
sha256sum -c SHA256SUMS
```

## References

- U. Haböck, D. Levit, S. Papini, *Circle STARKs*, IACR ePrint 2024/278 (2024).
- M. Hamburg, *Ed448-Goldilocks, a new elliptic curve*, IACR ePrint 2015/625 (2015).
- Polygon Zero, *Plonky2* (`p = 2^64 - 2^32 + 1`) and *Plonky3* (`Mersenne-31`, `BabyBear`, `KoalaBear`), open-source STARK toolkits.
- J. A. Solinas, *Generalized Mersenne Numbers*, Technical Report CORR 99-39, University of Waterloo (1999).
- A. Karatsuba, Y. Ofman (1962); C. S. Wallace (1964); J. Sklansky (1960); G. W. Reitwiesner (1960).

## License

MIT License — see [LICENSE](LICENSE).
