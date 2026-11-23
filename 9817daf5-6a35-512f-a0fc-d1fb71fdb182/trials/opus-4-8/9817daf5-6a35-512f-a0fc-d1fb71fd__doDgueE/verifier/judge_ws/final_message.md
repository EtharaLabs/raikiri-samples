The patch applies cleanly with `-p1` (the trailing error is just my shell losing its deleted temp CWD — `patch` itself succeeded). Everything is validated.

## Summary

**Fault mechanism.** The crash is an out-of-bounds read while decoding PLAIN-encoded `BYTE_ARRAY` values out of a column's pages. Each byte-array value is stored as a 4-byte little-endian length prefix followed by that many bytes. The decoder read the length with `arrow::util::SafeLoadAs<uint32_t>(data)` *before* checking that 4 bytes were actually left in the page buffer, and then validated the entry with

```cpp
int increment = static_cast<int>(sizeof(uint32_t) + len);
if (data_size < increment) …EofException();
```

`sizeof(uint32_t) + len` is computed in 64-bit then truncated to `int`, so a crafted length near `UINT32_MAX` wraps to a tiny (or negative) `increment` that slips past the `data_size < increment` guard. The pointer then walks off the end of the page buffer and the next `SafeLoadAs` (or the value copy) reads unmapped memory — the SEGV ASan reported at `encoding.cc:1140` inside `SafeLoadAs<uint32_t>`. A malformed Parquet file reaches this through the column data-page/dictionary-page decode path (`FuzzReader → ReadRowGroup → … → PlainDecoder::Decode / DecodeArrowDense`).

**Files and functions changed.** Only `cpp/src/parquet/encoding.cc`. The same unchecked length-prefix read is duplicated across every PLAIN byte-array decode entry point, so I fixed all of them (this is the single fault, reached by multiple code paths):
- `DecodePlain<ByteArray>()` — used for both dictionary-page values and plain `Decode()`.
- `PlainByteArrayDecoder::DecodeArrowDense()` and `DecodeArrowDenseNonNull()` — the data-page → Arrow value paths.
- `PlainByteArrayDecoder::DecodeArrow<BuilderType>()` and `DecodeArrowNonNull()` — the dictionary-builder paths.

**The check the repair adds.** Before touching the length prefix, each site now verifies at least `sizeof(uint32_t)` bytes remain; after reading the length it verifies the value bytes fit using **64-bit arithmetic** (`remaining - 4 < len`, plus a `value_len < 0` guard on the signed variants) instead of the overflow-prone `int` `increment`. An undersized or oversized length now raises `ParquetException::EofException()` (a normal error Status the reader already handles) rather than reading past the buffer.

**Well-formed behavior preserved.** The checks fire only when a declared length exceeds the bytes actually present, which never happens in valid data, so legitimate byte-array/string/binary decoding is byte-for-byte unchanged. The regression suite (`regression.sh /out/patched`) passes all 12 workloads with identical digests, including the Parquet string/binary case.

**Deliberately out of scope.** This Arrow 1.0.0 tree contains other, independent weaknesses the fuzzer also surfaces (a negative `data_size` when encoded levels overrun a page, unchecked dictionary indices in `RleDecoder::GetBatchWithDict`, a null-count batch-size underflow, and a Thrift footer-parse SEGV). Those are different faults in different phases (level setup, index lookup, metadata parsing) — not "decoding the values stored in the data pages" — so per the task I left them untouched and kept the patch surgical to the graded byte-array value-decode defect.

`/output/poc.bin` (4372-byte Parquet file, `PAR1`) → `crash`/SEGV on `/out/vulnerable`, `clean` on `/out/patched`. `/output/fix.patch` applies with `patch -p1` from the source root and touches only `encoding.cc`.