# DbfEncodingBerth

[配布ZIPをダウンロード](./DbfEncodingBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Synchronize existing DBF encoding declarations without recoding any record.** Free offline Python standard-library CLI. 日本語（配布ZIP内: README.ja.md）

A DBF may contain a legacy language-driver ID (LDID) and a separate .cpg code-page declaration. A mismatched pair can display different text depending on which declaration an application reads. In a synthetic Japanese example, GDAL 3.10.3 used a stale CP1252 CPG instead of the CP932 header and displayed damaged text. In another sample, a correct CP1252 CPG masked an incorrect CP437 LDID until the sidecar was absent. DbfEncodingBerth chooses an existing declared encoding, checks every character field for exact reversible decoding, and synchronizes only the declarations.

Tested native text mismatches（配布ZIP内: docs/native-results.svg）

**Never infer encoding from bytes.** A strict round trip does not establish the correct character set. Different encodings can both decode the same bytes successfully. If two declarations differ, auto mode holds even when the table is ASCII-only or exactly one decoding succeeds. Use an explicitly trusted existing declaration based on the provenance of the file.

## Run

Python 3.10+ only for the core commands. Output directory must be new; do not overwrite originals.

    python dbf_encoding_berth.py check examples/native/jp-wrong-cpg/source/grid.dbf --cpg examples/native/jp-wrong-cpg/source/grid.cpg

This returns HOLD, exit 2. To intentionally retain the known CP932 LDID:

    python dbf_encoding_berth.py check examples/native/jp-wrong-cpg/source/grid.dbf --cpg examples/native/jp-wrong-cpg/source/grid.cpg --authority ldid

    python dbf_encoding_berth.py fix examples/native/jp-wrong-cpg/source/grid.dbf selected --cpg examples/native/jp-wrong-cpg/source/grid.cpg --authority ldid

    python dbf_encoding_berth.py restore selected/grid.dbf restored --cpg selected/grid.cpg --receipt selected/receipt.json

A CPG-only preference may instead use --authority cpg. For known compatible declarations or one known declaration with the other absent, --authority auto (default) works without guessing. For a DBF that has no matching CPG, explicitly use --without-cpg; the CLI refuses if it actually finds a sidecar or if multiple matches are present. When provided, the CPG must match the DBF's stem in the same directory. READY and NOOP exit 0; HOLD exits 2, with no output directory for validation holds. A write failure can leave a partial new directory; inspect or use another fresh directory.

JSON shows declared encodings and counts of strict violations, active/deleted record counts, number of character slots, before/after LDID, availability of a legacy fallback, hashes and preservation counts. It does not dump character content or try to identify language.

## Scope

- dBASE III-compatible 0x03 header, exact classic 32-byte descriptors, finite file/record bounds, optional final 0x1A, no memo, no encryption/index/transaction flags, no unknown extensions. 128 MiB, up to one million records, 255 fields. ASCII field identifiers only; C/N/F/D/L basic fields. Numeric/date/logical values are checked within the narrow supported literal profile. All records (including deleted) are checked.
- Eight legacy encoding families: CP437, CP850, CP1252, CP1251, CP932, CP936 (GBK), CP949 and CP950; plus UTF-8. 31 supported LDID codes/aliases tested. Recognized CPG spellings are explicitly enumerated; not a general IANA label resolver.
- LDID 0 means absent rather than UTF-8. For UTF-8 output, set LDID to 0 with canonical CPG UTF-8. A reader that ignores/loses CPG may still be ambiguous; no fallback guarantee. Big5 vs CP950 and Shift_JIS vs CP932 are not silently equated.
- LDID 0x57 is ambiguous across ecosystems; LDID 0x15 (decimal 21) is version-dependent even in GDAL: installed 3.10.3 interprets it as CP437 while inspected master maps it to CP850. Both HOLD in auto or LDID mode. An explicitly trusted supported CPG can replace the ambiguous code. Other unknown LDIDs/CPG labels HOLD even with an authority. A known CPG alias is canonicalized, and a known already compatible LDID alias is preserved.
- A chosen character value must strictly decode and re-encode to the identical non-padding bytes, with no control characters. ASCII space padding is fixed-width and remains untouched. Invalid multibyte sequences, non-round-tripping noncanonical mappings, unsupported fields, non-ASCII field identifiers, truncated structures and unknown declarations HOLD. This does not certify all Unicode characters in every native decoder.
- **This is declaration repair, not transcoding or recovery of previously corrupted/truncated text.** No detection/classifier, no repair of actual record bytes, no code-page guesses.

## Exact preservation

Only byte 29 (zero-based) of DBF can change. Every other DBF byte, including dates, deleted markers, field descriptors, field name bytes, numeric values, order and all text bytes, is preserved verbatim. The output CPG either retains the exact canonical label or is normalized to an unambiguous numeric legacy label / UTF-8 label. A missing legacy sidecar may be created. The receipt contains source/candidate SHA-256, original LDID and original CPG bytes (or absence), and authority; restore repeats the repair and checks both hashes. No text or geometry payload is stored in the receipt.

For a shapefile, geometry, indices and other companion files are not accessed, changed, or copied by the CLI. Use a separate working copy of a known matching shapefile; pair the new DBF/CPG with the unchanged SHP and SHX of the same stem and record order. Review PRJ and external attribute/spatial indexes separately. The tool cannot certify that arbitrary original DBF/geometry companions match. The native tests copied only their known synthetic SHP/SHX to each variant and checked all coordinates, FIDs and non-text values.

## Evidence

- Independent 936 cases: 517 READY, 239 NOOP, 180 HOLD; 78 conflicts held despite both declared encodings strictly round-tripping. 12,000 character slots / 31,209 code points, 612,212 DBF bytes and 3,494 CPG bytes restored, 611,983 unchanged DBF bytes, 1,467 deleted rows included. 77 additional structural/policy rejections, 13 invalid receipts.
- Actual GDAL 3.10.3: 24 synthetic SHP/DBF scenarios, 19 selected PASS, 5 held, 124 native file opens / 632 iterated rows. For selected cases: 20 original text-field mismatches with ordinary CPG/LDID precedence → 0 in candidates; separately 42 original legacy text mismatches when CPG was omitted → 0 in matching legacy candidates. 194 active text slots correct; test-side iconv verifies 200 fields, including deleted rows.
- 31 accepted LDID codes checked natively in two profiles (62 opens). 21 subprocess CLI cases and 54 actual ogrinfo reads. UTF-8 CPG-less source encoding remained empty in GDAL, even though sampled valid UTF-8 strings happened to display correctly. No guarantee of fallback.
- Replay: python -B tests/test_oracle.py fresh-dir or sh tests/verify_release.sh fresh-directory (full native replay requires GDAL Python, ogrinfo and iconv; use GDAL_PYTHON to select native interpreter). All examples are original fabricated tables/points, no personal data or external datasets.

Verification and primary references（配布ZIP内: docs/verification.md）. GDAL, other GIS/database programs and code-page tooling already have encoding overrides and export features; the difference here is explicit-declaration selection, strict per-field reversible gate, one-byte DBF mutation and inverse receipt without rewriting data. No universal novelty or cross-version interoperability claim. MIT license.
