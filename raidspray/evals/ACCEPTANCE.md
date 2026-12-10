# raidspray acceptance

- DENY when source is unavailable.
- Never fall back to black-box scanning.
- One bug triggers bug-hop by shared mechanism.
- Second verification must differ materially from the first.
- A fix must retest original, neighbors and regression.
- Sample mode cannot produce unrestricted PASS.
- Edits after verification invalidate affected evidence.
- Repeated runs do not duplicate the same trap/fix.
- PASS requires complete requested scope and current evidence.
