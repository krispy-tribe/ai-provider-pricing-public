# AI provider pricing

Published prices for AI models, gathered once a day from public sources into one schema.

- `manifest.json`: every price, in schema `ai-provider-pricing/1`. Rates are US dollars for one million tokens;
  prices by another unit (an image, a second of audio or video) are US dollars for one unit.
- `history/<date>.json`: what changed that day, model by model, with the price before and after;
  `history/index.json` lists the days. The full list as it stood on any day is this branch's commit of that day.
- `<date>.json`: the same day's prices for models sold by their makers, in the row shape of Soothsayer's price
  catalogue. `manifest.json` names the newest one in `latest` and gives its SHA-256 in `sha256`.

## A price

| Field | Meaning |
|---|---|
| `id` | `<provider>/<model>`, lower case |
| `provider` | Who sells the call: a model's maker, a cloud (`amazon-bedrock`, `google-vertex`, `azure`, `azure-ai-foundry`), a host or a reseller |
| `model` | The model's id as that provider names it |
| `vendor` | Who made the model, where known |
| `mode` | `chat`, `embedding`, `image_generation`, `video_generation`, `audio_transcription`, `audio_speech`... where a source says |
| `modalities` | What the model takes in and gives out: `text`, `image`, `audio`, `video`, `pdf` |
| `rates` | Per million tokens: `input`, `output`, and where published `cache_read`, `cache_write_5m`, `cache_write_1h`, and tokens of another kind priced apart: `input_audio`, `output_audio`, `input_image`, `output_image`, `input_video`. Absent for a model sold only by another unit |
| `per_unit` | Per one unit: `image_output`, `image_input`, `second_output`, `second_input`, `million_characters_input`, `video_output`, `megapixel_output`, `megapixel_input`, `page`, `query`. A variant follows `@`: `second_output@1080p` |
| `tiers` | Rates that apply when the prompt is larger than `above_context` tokens |
| `service_tiers` | Rates for `batch`, `flex` and `priority` service where priced apart |
| `regions` | Regions whose rates differ from the base rates |
| `hash` | A fingerprint of what is charged (rates, per_unit, tiers, service levels, regions). It changes exactly when a price does: keep the hashes you have seen to know which models moved |
| `updated` | The day the hash last changed |
| `first_seen` | The day the model first appeared here |
| `sources` | Where the rates came from, the chosen source first |
| `agreement` | `single`, `agree` or `differ`; with `differ`, `alternatives` holds what the other sources say |

## Sources

Each run records in `manifest.json` which sources answered. Machine-readable sources are read directly; a
provider's own pricing page is read by a language model. Where the page and another source disagree, the other
source's figures are published and the page's are kept under `alternatives`; a model only the page lists is
published with `agreement: single` and `sources: ["page:<provider>"]`.

## Dated rows

`<date>.json` is the same list in the form Soothsayer reads, for the makers' own text models. A price that
changes is not overwritten there: the old row is ended with `to` on the day of the change and a new row
starts with `from` that day, so a call can be priced at the rate in force when it was made.

These figures are gathered automatically and may be wrong or out of date. The provider's own price list is the
authority; check it before relying on a number here.
