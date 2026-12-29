# Explanation of `main.ipynb`

This guide follows the notebook’s cell order. The notebook combines a homoglyph watermark prototype with targeted security, Unicode-persistence, and synchronization experiments; its later studies do not change the production embedding or recovery functions.

## Cell map

| Cell | Purpose |
|---|---|
| 0 | Imports, sample text, and a fresh random watermark key |
| 1 | Character maps, keyed pseudorandom selection, HMAC, embedding, recovery, and verification |
| 2 | Embeds a tag in the sample and reports eligible/selected slots |
| 3 | Checks correct-key recovery and several simple failure/attack cases |
| 4 | Interprets the authentication and security limits |
| 5 | Defines random insertion, replacement, and deletion helpers |
| 6–8 | Tests Unicode normalization and representative text-processing round trips |
| 9–10 | Compares repetition, Hamming coding, and synchronization markers |

## Watermarking flow (Cells 0–4)

Cell 0 defines the sample text and generates a new 32-byte secret key every time it runs. The same key is required to recover and verify a watermark; a real application must store and share it securely rather than regenerate it.

Cell 1 defines the encoding alphabet:

- `confusables` maps eligible Latin characters to visually similar Unicode characters. The base character represents bit `0`; its mapped variant represents bit `1`.
- `spaceMap` maps eight whitespace characters, including ordinary space, to all three-bit values from `000` to `111`. A character slot therefore carries one bit, while a whitespace slot carries three.

`KeyedPRNG` generates pseudorandom bytes using HMAC-SHA256 in counter mode. `_prng_for` derives separate streams for different purposes (position selection versus symbol choices) from the secret key and a digest of canonicalized text. `_eligible_slots` finds usable characters/spaces, and `_selected_slot_indices` shuffles their positions with that keyed stream until it has enough capacity.

The payload is a truncated 128-bit HMAC-SHA256 tag over the original UTF-8 text:

```python
return hmac.new(key, text.encode("utf-8"), hashlib.sha256).digest()[:16]
```

`embed_watermark` converts those 16 bytes to bits, places the bits in selected slots, and assigns pseudorandom symbols to unused eligible slots. Any unused bits in the final three-bit slot are also randomized. The extra randomization makes a simple fixed-order scan less informative; it is not encryption.

`recover_watermark` repeats the keyed slot selection and decodes the symbols into candidate tag bytes. It does **not** authenticate them by itself. `verify_watermark` recomputes the tag for the claimed original text and compares it with `hmac.compare_digest`.

Cells 2–3 demonstrate this flow. The assertions check recovery with the correct key and rejection with a wrong key, canonicalizing the watermark symbols, deleting an eligible character, and reading slots in fixed order. These are demonstrations on the sample, not a general security proof. Cell 4 explains the boundary: HMAC provides authenticity, not confidentiality or general robustness. Normalization, edits that change slot selection, statistical analysis, or key compromise can still defeat or expose the watermark.

## Perturbation helpers (Cell 5)

`_number_of_changes` validates a percentage and rounds it to a whole-character count. `add_random_characters`, `replace_random_characters`, and `delete_random_characters` apply that many random insertions, substitutions, or deletions. They are reusable helpers; the notebook’s later measured studies use their own explicit test cases rather than calling these helpers.

## Unicode and application-style tests (Cells 6–8)

The experiment builds 100 unique inputs for each operation, with 20 inputs in each category: baseline, U+F971, U+2000, repeated ASCII spaces, and LF line endings. Nine operations produce 900 trials total:

- NFC and NFKC normalization
- UTF-8 file save/reopen, JSON serialize/parse, HTML entity encode/decode, and SQLite `TEXT` insert/select
- A browser-like whitespace projection, CMS-style whitespace-to-ASCII conversion, and LF-to-CRLF conversion

For each trial, it records whether the string changed, whether the eligible-slot count changed, whether extraction failed, and whether the recovered tag authenticated against the original text. Exact file/serialization/database round trips are asserted to preserve all 100 tags. Results are also written to `unicode_results.json`.

The saved run reports 560 authenticated recoveries out of 900 (62.2%). NFC and NFKC each authenticate 0/100; the four exact storage/serialization round trips each authenticate 100/100; the browser-like projection and LF-to-CRLF each authenticate 80/100; CMS-style whitespace conversion authenticates 0/100. These are results for the notebook’s transformations and corpus, not guarantees about every product.

The code also prints the Unicode names and mappings. U+F971 is not a watermark symbol and normalizes to U+8FB0. U+2000 is a mapped three-bit whitespace symbol; NFC changes it to U+2002, while NFKC changes it to ordinary U+0020. A separate single-browser probe found that DOM `textContent` preserved the tested characters, while `innerText` collapsed a pair of ASCII spaces. That observation is limited to that browser path.

## Synchronization and error-control study (Cells 9–10)

This is an evaluation of the extracted 128-bit tag stream, not a change to `embed_watermark` or `recover_watermark`. Five schemes are compared:

1. Raw HMAC bits
2. Three concatenated copies with majority voting
3. Hamming(7,4) error-correction coding
4. Raw data split into 16-bit blocks with indexed markers
5. Hamming(7,4) blocks with the same markers

Each scheme is tested under seven deterministic channels: clean transfer, a coded-bit flip, one- and three-bit carrier-symbol substitutions, insertion or deletion of one selected slot, and a contiguous 50% slot copy. The test-only HMAC key and seeded random generator make the 100 trials per scheme/channel reproducible. The carrier estimate uses the sample text’s actual mix of one-bit and three-bit slots.

Marker frames are 12 bits: a six-bit sync pattern, three-bit block index, two-bit check, and terminating zero. Data is stuffed after four consecutive ones so an unaltered block cannot contain the sync pattern. Hamming coding can correct one flipped bit per codeword, while repetition can outvote one changed copy. Neither method alone restores alignment after arbitrary insertions/deletions; markers can locate later intact blocks, but cannot recreate missing data. Authentication is counted separately and succeeds only when the complete recovered tag matches.

The saved measurements show these trade-offs:

| Scheme | Mean encoded overhead over 128 payload bits |
|---|---:|
| Raw HMAC | 0% |
| Three copies | 200% |
| Hamming(7,4) | 75% |
| Raw plus markers | 77.9% |
| Hamming(7,4) plus markers | 156.3% |

Every scheme authenticated 100/100 clean trials. A single coded-bit flip authenticated 100/100 with Hamming alone, but 77/100 with markers plus Hamming because a change can also invalidate a stuffed frame. After a selected-slot deletion, raw data recovered about 95.9 correct bits on average; raw plus markers recovered about 112.9 correct bits, and Hamming plus markers about 113.0. Neither marker scheme authenticates the full tag in that deletion test. A 50% partial copy yields some known blocks but no full-tag authentication.

These are sample-specific estimates. The channel simulation starts from the extracted bitstream and deliberately leaves marker bits untouched; it does not model document edits changing the production protocol’s keyed position selection. The marker/ECC results therefore illustrate possible recovery/capacity trade-offs, not production robustness guarantees.

## Running the notebook

Run cells from top to bottom so the maps, keys, and helper functions exist before later cells use them. Rerunning Cell 0 creates a different production-demo key; the Unicode and synchronization studies instead use fixed public test-only keys for repeatable measurements.
