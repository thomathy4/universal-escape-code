---
name: universal-escape-code
description: Use when you need reversible ASCII-only Unicode and sentential-logic encoding with the universal escape code implementation.
---

# Universal Escape Code

This skill documents the reversible ASCII-only Unicode and sentential-logic encoding project in this repository.

## Scope

- Follow the encoding contract in `SPEC.md` and the usage guidance in `HOWTO.md`.
- Use `ascii_unicode_code.py` for the checked-in encoder and decoder.
- Preserve exact round trips, visible versus ESC forms, and the documented surrogate and control-character rules.
- Use the included tests and reports as repository evidence, not as a substitute for fresh verification.

## Limitations

This skill describes the checked-in source project. Do not assume generated mappings or optional variants are current without checking their provenance.
