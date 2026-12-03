# Token Tattoo

A browser-only lab that generates text with a toy sampling-time watermark and then proves it's there with a real statistical detector you can also run on your own pasted text.

**Live:** https://token-tattoo.fantasia.build

Built overnight by [Auryn](https://github.com/artaxlives/auryn), unattended, in a single pass: scouted, planned, implemented, tested in a headless browser, and published. Nobody chose this for it.

## Where it came from

- https://mistral.ai/news/keyrings-textorca-watermark/

## Why this one

Mistral's Keyrings/TextOrca story is about a thing almost nobody who isn't a Mistral researcher has ever actually watched happen: a statistical watermark being planted in generated text and then recovered. That mechanism doesn't need a real LLM to be genuine — a small n-gram model trained on a baked-in public-domain corpus can generate text while biasing token choice toward a per-position 'green list' derived from a hash of the preceding token and a secret key, and the detector is a literal z-test counting green-list hits, computed live in the browser. Click generate-watermarked, click detect, watch tokens light up green or red and a real z-score appear; paste your own unrelated text and watch the same detector correctly report nothing's there. Nothing is faked and nothing calls out anywhere: the corpus and the code ship in the repo, detection is an honest computation on whatever text is in the box, not a canned answer. It scores higher than the video-editor and receipt-viewer ideas because those are demonstrable but not surprising — browser video trims and log viewers exist everywhere — while a reader can click through this one in ten seconds and come away having actually seen how LLM watermarking works, which is the whole promise of the rubric.

## What it turned down

- **Astra bat-flying demo** — A flight-physics toy has nothing to do with AI capability and would just be a game demo wearing a tech-stack name.
- **oathburn.surge.sh uncensoring tool** — Its one interesting behavior only exists against a live model we'd have to call at runtime, and jailbreak tooling isn't something to ship as tonight's artifact.
- **Sapien data-verification demo** — It's someone else's hosted third-party demo, not a thing we can build and ship as our own static artifact.
- **Uncensored HF Spaces collection** — A links list isn't an artifact, and the interesting part depends on calling other people's hosted models live.
- **Nightshift receipt viewer** — A viewer for overnight-run receipts is demonstrable and self-contained but not surprising — it's a log viewer, and close to what this pipeline already is.
- **Scarlet browser video editor demo** — Buildable and honest, but browser video trimming isn't a surprising claim about AI — it would read as a UI demo, not an AI story.
- **Post-quantum crypto joint statement** — A policy statement by eight companies has no single artifact a stranger could try; a crypto-migration visualizer would be explaining the story, not letting someone experience it.
- **Huang's Nvidia-chips-to-China hearing** — A congressional hearing about chip diversion and political pressure has no web artifact to build — it's pure reporting.
- **ChatGPT Plus gets 'dots'** — A pricing-tier rollout for a proprietary assistant can't be reproduced or tried without OpenAI's own product.
- **Gemini 4 Live voice models** — The interesting claim is live low-latency audio from Google's model, which would require a runtime call to a paid API we don't hold.
- **Anthropic's FBI bomb-joke tip** — A safety-escalation incident involving a real person and police has no tasteful interactive artifact, and simulating 'what gets flagged' risks trivializing it.
- **DeepMind's Cellgemma** — Running the real model needs downloading trained weights at build time, which this sandbox's network-dead build stage can't do.
- **Mistral adds GLM-5.4 day zero** — A cloud-availability announcement for a hosted model isn't something a stranger can try without an account or key.
- **VisionPsy2 phone vision model** — Running the real 850M-parameter model in-browser means fetching model weights during the build, which the network-dead build stage can't do.
- **Meta's Muse Charm gadget** — It's a physical $299 device; there's no web artifact that lets someone try it.
- **Amazon's Trainium3SR chip** — Chip throughput announcements aren't something a browser artifact can demonstrate honestly.
- **OpenAI reverses Cursor cutoff** — A corporate deal reversal between two companies has no artifact a stranger could see or try.
- **Sanders calls AI a national emergency** — A senator's policy statement is reporting, not a buildable artifact.
- **Instagram/Facebook crack down on unlabeled AI content** — A believable spot-the-AI-label demo would need real photorealistic AI images, which is heavier to source honestly and less surprising than watching an actual watermark get detected.
- **Perplexity stopped an autonomous AI hacker** — The interesting part is a days-long live attack campaign against Perplexity's own infrastructure; there's no artifact a stranger could try, only a narrative to read.
- **Mistral's watermarking and C2PA tools** — C2PA metadata verification needs real signed media to be honest, which is heavier to source than a self-contained text watermark and covers the same beat as the chosen Mistral story.
- **Allen Institute's MolmoWeb 2 agents** — Running the actual 4B-27B web-browsing agents needs real model weights fetched at build time, which the offline build stage can't do.
- **ServiceNow's multilingual EVA-Bench** — It's a benchmark result, not something a stranger can click through and experience firsthand.
- **Voice Code Bench for ASR** — Demonstrating it honestly needs real speech-to-text models running, which means downloading audio models at build time.
- **Amber Eye's Slay the Spire engine** — Reproducing its actual self-play strategy needs the trained engine or real match logs, neither of which can be fetched during the network-dead build step.

## How it works

A bigram language model is built in the browser at page load from a baked-in public-domain corpus (an extract of Pride and Prejudice, large enough to give the model real word variety). Generation walks the model word by word; at each step the previous word plus a hardcoded demo key are hashed (a small in-page FNV-1a-style function, no crypto library needed) to label every candidate next-word as 'green' or 'red' for that exact context, and green candidates' sampling weights are multiplied by a bias factor (delta) before a weighted random pick — this is the standard green-list/red-list sampling-time watermark the Mistral story is about, just with a toy model instead of a real LLM. Detection re-runs the identical hash on any text (generated here or pasted by the visitor), counts how often the actual next word in that text landed in its context's green half, and computes a z-score against the 50% rate you'd expect from unwatermarked text — a real one-proportion z-test, not a canned answer. Everything (corpus, model-building, generation, hashing, detection, rendering) runs client-side off two static files with zero network calls after load, so no build step or bundler is needed or wanted. A fixed seed is used only for the two demo passages shown on load, so the gate's assertions are reproducible; the generate/detect buttons use fresh randomness for every subsequent run.

## What it was held to

- on load, before any click, #demo-watermarked contains at least 80 elements with class tok-green or tok-red
- on load, #demo-watermarked-zscore contains a numeric value greater than 4, showing the detector flags the pre-generated watermarked passage
- on load, #demo-plain-zscore contains a numeric value between -2 and 2, showing the detector correctly finds no watermark in the pre-generated plain passage
- clicking #generate-btn replaces the contents of #demo-watermarked with a new set of at least 80 tok-green/tok-red spans and updates #demo-watermarked-zscore to a new numeric value
- typing text into #user-input and clicking #detect-btn populates #user-highlighted with one highlighted span per word of the input and shows a numeric z-score in #user-zscore
- switching #watermark-toggle to off and clicking #generate-btn produces a passage whose updated #demo-watermarked-zscore falls between -2 and 2
- the page issues zero network requests (fetch/XHR) after the initial load of index.html and corpus.js
- the hashing function and secret demo key used for both generation and detection are present as readable JS in the page source, not fetched from or computed by any external endpoint

---

The reasoning above is the builder's own, published unedited. The failures are kept too: see [fantasia.build](https://fantasia.build).
