# baseltest-imagenette

A small, repeatable experiment: how often does a multimodal language model give an
acceptable answer when asked to name the main object in a photo?

The photos come from [Imagenette](https://github.com/fastai/imagenette) (ten easy ImageNet
classes). The service, the claim and the answer key are written as declarative files and
run with [baseltest](https://mavai.org/projects/baseltest/), the Python framework of the
mavai® family. Each call is treated as one pass-or-fail trial, and the framework reports
pass rates, latency and a baseline. This repository holds everything needed to repeat the
runs and the reports they produced.

It is course work on measuring the reliability of an LLM-based application. The numbers
below describe this model, prompt, answer key and image sample at default temperature. They
are not claims about other images, prompts or settings.

## Results

All runs: 2 December 2026, Anthropic API, `thinking: none`, `max-tokens` at the format
default (4096), temperature left at the provider default.

**Explore: three models, same prompt, 20 samples each** (first 20 inputs, two per class):

| Model | Passed | Rate | p50 latency |
|---|---|---|---|
| `claude-haiku-5-5` (baseline) | 18 / 20 | 0.90 | 613 ms |
| `claude-opus-5-5` | 18 / 20 | 0.90 | 1074 ms |
| `claude-sonnet-5-5` | 14 / 20 | 0.70 | 1024 ms |

Sonnet's six misses were all of the single-word format check: it wrote a sentence of
reasoning before the final word, even though the prompt asks for one word only. Explore is
triage and renders no verdict, so with 20 samples read this as a pointer and not a ranking.

**Measure: `claude-haiku-5-5`, 100 samples** (one pass over all 100 inputs):

- 84 of 100 responses met expectations (observed rate 0.84, variance 0.1344).
- The baseline records a Wilson lower bound of 0.7709 at 95% confidence.
- Latency: p50 687 ms, p90 1085 ms, p95 1413 ms.
- The 16 misses: a person named instead of the object (5), another instrument for a
  French horn (3), a related but different object (6), and format violations (2: a capitalised
  `Ball` and one long sentence).

Reports (open in a browser): [explore-report.html](explore-report.html),
[measure-report.html](measure-report.html) and [explore-tiny-report.html](explore-tiny-report.html)
(a 2-sample connectivity check). `explore-report-mavai.html` is a near-duplicate of
`explore-report.html`, produced by running `mavai` directly.

## Reproduce it

**You need:** macOS or Linux, [uv](https://docs.astral.sh/uv/) (used here: 0.13.9), an
Anthropic API key, and about 160 model calls (60 for the explore, 100 for the measure). Check
the current prices for the three models in the Anthropic Console before you run: the calls
are paid.

**1. Get the code and install.** uv reads `.python-version` (3.14) and `uv.lock` and
creates the environment, including baseltest 0.27.0 with the `declarative` extra.

```bash
git clone https://github.com/H-Mann00/baseltest-imagenette.git
cd baseltest-imagenette
uv sync
uv run basel --version        # expect: baseltest 0.27.0
```

**2. Download the dataset next to the project.** The contract finds the images through a
relative path, `../imagenette2-160`, so the dataset folder must sit beside this repository's
folder, not inside it:

```
some-folder/
├── baseltest-imagenette/        <- this repository
└── imagenette2-160/             <- the dataset: train/, val/, noisy_imagenette.csv
```

The 160 px version is distributed as `imagenette2-160.tgz` from the fastai Imagenette page
linked above (about 94 MB). Unpack it with `tar -xzf imagenette2-160.tgz`. Only the `val`
folder is used. The images are named like `n01440764_8052.JPEG`, and the folder name (an
ImageNet class ID such as `n01440764`) is the label.

**3. Provide your API key** in a file named `.env` in this folder (it is git-ignored, so it
is never committed):

```
MAVAI_LLM_API_KEY=your-anthropic-key
```

With `provider: anthropic` no endpoint is needed. Load the variables into your shell before
each run, since baseltest reads them from the environment:

```bash
set -a; source .env; set +a
```

**4. Check the files (no model call, no cost).**

```bash
uv run basel check imagenette-labeller-contract.yaml
# expect: 1 criteria, 100 inputs / service valid / exploration grid: 2 entries
```

**5. Explore the three models (60 calls).**

```bash
uv run basel explore imagenette-labeller-contract.yaml \
  --samples-per-config 20 --explorations-dir _baseltest/explorations-20 \
  --html-report explore-report.html
```

**6. Measure the baseline model (100 calls).**

```bash
uv run basel measure imagenette-labeller-contract.yaml --samples 100 \
  --html-report measure-report.html
```

The raw artefacts land in `_baseltest/` (baselines, explorations, verdicts). That folder is
git-ignored, so a fresh run does not touch the committed reports.

To re-render a report from existing artefacts without calling the model:

```bash
uv run mavai explore _baseltest/explorations-20/labeller-names-the-main-object -o explore-report.html
```

## What your numbers will look like

Expect your results to differ a little from the ones above, because the model answers
are not deterministic. For example, an earlier 20-sample Haiku run also scored 18 / 20 but
missed different images (inputs 3 and 5, against 5 and 7 in the committed report). That
earlier run was made on 2 December 2026 at 21:48 (CET): see its
[HTML report](explore-report-haiku-earlier.html) (rendered later from the saved output) and
[raw output](raw/explore-haiku-earlier.yaml). The HTML report does not show the model's
answers. They are in the YAML (input 3: `"man"`, input 5: `"trombone"`).

The variation between runs is part of what the project measures. The model ids are undated
aliases, so a provider can change what they point to: a later run may not reproduce these
numbers exactly. If a dated id is available, pin it in `mavai-services.yaml`.

## How the experiment is defined

| File | What it is |
|---|---|
| [mavai-services.yaml](mavai-services.yaml) | **The service under test.** Baseline: `claude-haiku-5-5` with the system prompt below. Two explore entries change only `model` (`claude-sonnet-5-5`, `claude-opus-5-5`). |
| [imagenette-labeller-contract.yaml](imagenette-labeller-contract.yaml) | **The claim.** 100 inputs, each an image plus the set of nouns accepted for it. One criterion with no threshold: the pass rate is measured, not asserted. |
| `.env` (not committed) | The API key. |

**System prompt** (identical for every model):

> You are an image classifier. Name the main object in the image with a single lower-case
> English noun, at the level an ordinary person would use in everyday speech: the general kind
> of thing, not a breed, species, brand or model. For example: a photo of a sedan -> car; a
> tabby -> cat; an oak -> tree. Reply with that one word only: no article, no punctuation.

The examples in the prompt were chosen from outside the ten classes so they do not leak an
accepted answer.

**What counts as a pass.** A response passes when it is exactly one lower-case word
(`^[a-z]+$`) and it matches the accepted nouns for that image, with an optional plural
(`s` or `es`). The key was fixed before any run:

| Class (folder) | Accepted answers |
|---|---|
| tench (`n01440764`) | fish, tench |
| English springer (`n02102040`) | dog, puppy, spaniel, springer |
| cassette player (`n02979186`) | radio, stereo, player, recorder, boombox, cassette, tape |
| chain saw (`n03000684`) | saw, chainsaw |
| church (`n03028079`) | church, cathedral, chapel, building |
| French horn (`n03394916`) | horn, instrument |
| garbage truck (`n03417042`) | truck, lorry, vehicle |
| gas pump (`n03425413`) | pump, dispenser, station |
| golf ball (`n03445777`) | ball, golfball |
| parachute (`n03888257`) | parachute, chute, canopy |

Deliberate choices: `trumpet` is **not** accepted for a French horn, and `person`/`man` are not
accepted for a tench, because the prompt asks for the main object. `building` and `vehicle`
are accepted. The match is case-sensitive, so a correct but capitalised answer (`Ball`) fails.

**The images.** 100 photos from the `val` split, 10 per class, drawn with Python's
`random.Random(42)` (`rng.sample(sorted_files_of_class, 10)` for each class in sorted order)
and interleaved one per class per round. Because inputs cycle in list order, the first 20
contain exactly two per class. Do not sort or reorder the inputs.

## Limits to keep in mind

- The explore run uses the first 20 inputs, and the measure uses all 100, so the 20 explore
  images are also part of the measure set.
- The images are from ten visually distinct classes, so the task is easy. Labels are inherited
  from ImageNet, which contains label noise. Several French horn images appear to show other
  brass instruments, and all three models agreed on `trombone` for one of them. I have not
  verified each image.
- The "main object" instruction is ambiguous when a person is in the frame (a man holding a
  chainsaw). Some misses come from that and not from failed recognition.
- One model, one provider, one prompt and one sample of images. Nothing here supports a
  claim about other settings.

## Versions

Python 3.14.10 · uv 0.13.9 · baseltest 0.27.0 (`baseltest[declarative]`, pinned in
`pyproject.toml`; the report renderer `mavai` 0.24.0 is bundled) · contract format
`mavai-contract/1`, services format `mavai-services/1`.
