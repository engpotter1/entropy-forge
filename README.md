# Entropy Forge — key strength laboratory

Entropy Forge is a single-file, offline key-strength instrument. You generate a key with the browser's cryptographic random source or paste your own, and the page computes exactly how many guesses an attacker would need to find it: keyspace, log2 entropy, an empirical Shannon entropy figure for what you actually typed, and the wall-clock time to crack it at four stated attack speeds. It is honest about its own limits, saying on the page that the attack speeds are assumptions rather than measurements and that the Shannon figure is a lower bound on compressibility rather than a security measure. Nothing you type leaves the page; the file contains no network code, embeds its fonts, and runs from disk.

Built for the 2026 student hackathon season, and currently entered in ECWOC.

Live: https://entropy-forge.surge.sh

`entropy-forge.html` is the whole application. `BUILDLOG.md` is the dated build record, including the verification pass (headless Chrome at 390 and 1280 widths, zero horizontal overflow, zero console errors).
