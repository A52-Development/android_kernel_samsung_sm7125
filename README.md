# Test kernels for the Galaxy A52 4G

For the SM-A525F and SM-A525M with LineageOS 24. None of these has run on a phone yet.

| File | What is in it |
|---|---|
| `a52q-kernel-round1-no-fixes.zip` | The LineageOS kernel without any fixes |
| `a52q-kernel-round2-fixes-01-12.zip` | With fixes 01 to 12 |
| `a52q-kernel-round3-all-32-fixes.zip` | With all 32 fixes |

The source is this repository's `lineage-24.0` branch at 27e3ac7947d5, plus the numbered pull requests. `SHA256SUMS.txt` holds the checksums.

Install these only over LineageOS 24 on the A52 4G, never over Samsung's own software or on another model. Keep the LineageOS zip on your computer, because installing it again brings the original kernel back.

This branch holds only these files. Don't merge it into `lineage-24.0`.
