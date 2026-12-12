# clone-lin-lfj-sample

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `SampleMath`
(uint64-scale leftover of four small oracle-sample fields packed as
`length + cid*256 + vol*16777216 + life*1099511627776`, floor weighted
average of two cumulatives, and checked `cum + value*dt`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_sample/`, `make lfj-sample-proof`).

## What this is

Original LIN (`src/lin_lfj_sample.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Fields and weights are function arguments.

## What this is not

- Not mainnet bytes32 / uint256 / uint64 / uint40 SampleMath parity
- Yul `Encoded.set` / `decodeUint64`, `OFFSET_SAMPLE_CREATION=216`, `MASK_UINT64`, cumulativeBinCrossed uint64, createdAt uint40 are **not executed**
- PackedUint128Math leftover is cloned separately
- Field overflow, negatives, product overflow and WAD-scale fields fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `POW_ID = 256`, `POW_VOL = 16777216`, `POW_LIFE = 1099511627776`
- `encode(1, 100, 200, 8) = 8799448491009` unpacks length=1 cid=100 vol=200 life=8
- `encode(255, 65535, 65535, 255) = 281474976710655`
- 50/50 weighted average of ids 100 and 200 is 150
- 3:1 weighted average of ids 100 and 200 is 125
- `weight2==0` returns sample1; `weight1==0` returns sample2
- 1-tick pair (1, 0) floors to 0 remainder 1
- reconstruction: `avg*(w1+w2) + rem == c1*w1 + c2*w2` when both weights > 0
- `update(1000, 50, 2) = 1100`; overflow `65535+1` fail-closes
- `last(8, 100) = 108`
- WAD fields and negatives fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/SampleMath.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `1e52ff02788ad9ee9845bc89120bcc58ec420329` SHA-256 `758293af2bdee11b9635190ecbebe687163f770c9e2ced735f9e7b390daf1747`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
