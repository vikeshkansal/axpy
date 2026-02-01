# AVX-512 AXPY (y = αx + y)

## What the Code Does
Computes the AXPY operation `y = αx + y` on dense double-precision vectors read from binary files, then writes the updated `y` vector back to disk.

---

## Key Design Choices

- **Binary I/O**: Vectors are read and written in raw binary for minimal overhead.
- **AVX-512 SIMD**: Uses 512-bit registers to process **8 doubles per iteration**.
- **Broadcast Scalar**: `alpha` is broadcast once using `_mm512_set1_pd`.
- **FMA Usage**: `_mm512_fmadd_pd` computes `αx + y` in a single instruction.
- **In-Place Update**: Results are written directly back into `y`.

---

## Tail Handling

- A scalar loop handles remaining elements when `n % 8 != 0`.

---

## Assumptions / Notes

- Uses unaligned loads/stores (`_mm512_loadu_pd`, `_mm512_storeu_pd`).
- Assumes input vectors are dense and contiguous.

