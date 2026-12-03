# Changed from the plan

Implemented the two-file, buildless browser lab: inline UI/styles/logic in index.html and a public-domain corpus string in corpus.js. The corpus contains 6,025 word tokens (6,029 whitespace-separated items), extracted from the opening chapters of Jane Austen’s Pride and Prejudice. Source: https://jacklynch.net/Texts/pride.html ; modern editorial annotations and paragraph numbers were removed. No runtime external resources are used.

The initial passages are computed synchronously at page load using fixed seeds (42 and 83), rather than stored as duplicate precomputed text. Both contain 180 words. Initial detector scores are 8.74 (watermarked) and −0.37 (plain). Subsequent generation uses fresh Math.random samples, without rejection sampling or score manipulation. The detector is deterministic for identical input, as required by the shared hash rule. The initial user-input detector also contains and analyzes a 130-word original corpus excerpt.

Objection to the acceptance contract: genuinely random unwatermarked samples cannot be guaranteed to score strictly between −2 and 2; even the ideal independent null puts roughly 5% outside that interval. Likewise, a freshly generated passage can legitimately have the same numeric score as a previous passage. Implemented genuine sampling and the requested z-test anyway, rather than filtering samples to force those assertions. Repeated bigrams and fixed-key corpus effects further violate strict independent-trial assumptions; the page explains this limitation and does not claim calibrated authorship detection.

The first word has a neutral span and is excluded from the denominator because it has no previous context. Each remaining word is green or red. A final avalanche after FNV-1a avoids using FNV’s poorly mixed low-order bit. The readable demo key and hash are shared by generation and detection. Green weights multiply by delta (default 10×), with an optional 2–20× slider.

# Could not do

No implementation capability was missing. The probabilistic guarantees described above are mathematically incompatible with unrestricted fresh random generation.

Validation: opened and executed both files in a Node VM with a minimal DOM harness; confirmed populated samples, initial score thresholds, regeneration, input word spans, punctuation handling, literal rendering of HTML-like input, empty input feedback, and the off toggle. Every local src/href resolves. No fetch/XHR or third-party runtime assets. The harness remains outside the project so the deliverable stays two application files plus these notes.

# Omitted for lack of a service

None. This application needs no service, account, image renderer, API key, or build tooling.
