# Blood PDF lexer

Copied from
[anomalyco/blood, pkg/pdf](https://github.com/anomalyco/blood/tree/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/pdf) at
v0.0.28, commit `c3b7430d145ebedb7248e0b92a86780d14c8c211`. See [LICENSE](LICENSE).

The public reader hides the token cursor and raw token spans. Goya needs both to splice content without formatting
unmodified operands. The copy of `lexer.blood` uses private declarations and `Token` fields in `goya.pdf`, a private
free constructor and explicit references to `pdf.Error` and `pdf.MAX_PAREN_DEPTH`. Unused upstream decoders and helpers
(`skip_ws_comments`, literal/hex string decoders, `parse_pdf_real`, `try_read_ref_tail`) are trimmed to the smallest
unit needed. The three lexer tests and their helpers come from `pdf_tests.blood` with the same adjustments. Compare the
retained functions with the pinned source at each upgrade. Remove the copy when public token spans and decoding pass the
lexer and editing tests.
