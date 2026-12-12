# clone-lin-uniswap-v4-unsafemath

Experimental LIN clone of Uniswap v4 `UnsafeMath.divRoundingUp` /
`simpleMulDiv` (uint64-scale leftover).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_unsafemath/`, `make uniswap-v4-unsafemath-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_unsafemath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Dividend, divisor and fee pips are function arguments.

## What this is not

- Not mainnet uint256 wrapping Yul Uniswap v4 UnsafeMath parity
- Yul assembly, `div`/`mod`/`gt`/`mul` wrapping and division-by-zero-returns-0 are **not executed**
- TickMath, TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes, SwapMath, LiquidityMath and FullMath 512-bit CRT are cloned separately
- `y<=0`, `x<0` and `a*b` overflow fail-close; WAD `1e18*997/1000` fail-closes on int64
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/UnsafeMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `ed88beca38d5ff65eff1532d5b3cf256231bb013` SHA-256 `2de236e7ca0b9572a6b0184557565b6fd54e177224e202c727fe248785ede427`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
