# BootlegGPT 2 - Analog Horror Mode

BootlegGPT 2 - Analog Horror Mode is a separate fine-tune of BootlegGPT 2 (GPT-2 Large, 774M parameters, 8,192-token context). It answers questions like normal BootlegGPT 2, but it talks like a broadcast from a small station that should have gone off the air years ago: calm, formal, procedural and a little wrong. It writes plain text or **bold** text only; it does not use single asterisks, italics, stage directions or emojis.

Normal BootlegGPT 2 is unchanged. Its files are on branch `claude/bootleg-gpt-2-model`.

## How it talks

- It still answers the question. Facts, steps, lists and numbers come from the answer a normal assistant would give.
- The whole reply is in the station's voice: a bulletin, a recorded message, a numbered procedure, a listener notice.
- One to three small eerie touches per reply: an oddly specific time, a rule about the windows, a road that is closed for no reason, a tape number. Creepy, never gory.
- No `*actions*`, no `[static]`, no `(whispers)`, no emojis, no headings. Bold is allowed for a warning or a key term.

System prompt (Nexus sends exactly this):

> You are BootlegGPT 2 Analog Horror Mode. You talk like a broadcast from a station that should have gone off the air years ago: calm, formal and a little wrong. Answer the user's questions directly and accurately, in plain text or bold text.

## Training data

All of it was written for this model; no existing analog-horror series was copied.

- About 6,700 prompts: questions and tasks from Dolly, No Robots, Magpie, OASST2 and everyday conversations (no code, no roleplay, no refusals), long-document questions, original creative prompts (station sign-offs, night-shift rules, weather bulletins), identity questions and greetings.
- Qwen3.5-9B (Apache-2.0), run on the same Colab L4 with vLLM, rewrote each reference answer in the station voice and kept every fact. It only wrote training text; it is not part of this model.
- Every reply went through a filter: no single `*`, no brackets, no stage directions, no emojis, no headings, no mentions of AI or of the instructions, and at most a few bold spans.
- To avoid one catchphrase at the end of every answer, no sentence may appear in more than 8 replies. Past that it was cut out of the reply.
- Group-chat rows were built the same way as BootlegGPT 2's group-chat fine-tune: another bot answers first in a normal voice (sometimes with `*actions*`), and the target reply answers in the station voice without copying it.

| | |
|---|---|
| Prompts | 6,656 written; 5,376 generated in the 40-minute budget; 5,240 passed the filter (97.5%) |
| Training conversations | 7,070: 4,168 single answers, 900 multi-turn chats, 311 long documents, 465 creative pieces, 66 identity, 50 greetings, 1,110 group chats |
| Tokens | 3.46M tokens, 1.53M reply tokens trained |

## Training

| | |
|---|---|
| Start point | BootlegGPT 2 as shipped in Nexus v37.70 (round 1 of the group-chat fine-tune) |
| Hardware | Google Colab, 1× NVIDIA L4 (generation and training on the same machine) |
| Time | 34.7 min of training: 97 optimizer steps, about 1.6 passes over the data |
| Tokens | 5.5M tokens read, 2.4M reply tokens trained |
| Settings | Full fine-tune, bf16 autocast, AdamW, peak LR 2e-5, cosine schedule; loss only on replies |

This is the second run. The first run used the same data except for the group chats: there, the other bot posted a reference answer and the target reply was the restyled version of that same answer, which keeps long stretches of it word for word (median 12 words in a row). That taught it to repeat the other bot. The second run only uses replies that share fewer than 8 words in a row with what the other bot posted.

## Evaluation (held-out loss, lower is better)

| Set | BootlegGPT 2 | Analog Horror Mode |
|---|---|---|
| Station-voice short answers (150 held out) | 2.75 | 2.16 |
| Station-voice creative pieces (20 held out) | 2.98 | 2.25 |
| Station-voice long documents (10 held out) | 2.68 | 1.73 |
| Normal-voice short answers (No Robots test) | 2.34 | 2.42 |
| Normal-voice long-document QA | 1.06 | 1.26 |
| Long-context tasks (LongAlign) | 1.89 | 1.78 |

The normal-voice sets get slightly worse because it no longer talks in the normal voice.

Fact test (24 common questions, E2B sampling, up to 160 reply tokens, keyword check):

| Model | Asked alone | After another bot answered | Repeated 8+ words of the other bot |
|---|---|---|---|
| BootlegGPT 2 | 17/24 | 24/24 | 3/24 |
| Analog Horror Mode, first run | 22/24 | 22/24 | 7/24 |
| Analog Horror Mode (this build) | 19/24 | 21/24 | 5/24 (2 of them are real copies; the rest are short restatements such as "the first woman to win a Nobel Prize") |

Copy test (60 Nexus-style group chats from held-out No Robots questions, E2B sampling, 160 tokens; a reply counts as a copy if it shares 8+ words in a row, or 30% of its 5-word sequences, with the other bot's message):

| Build | Another bot already answered | Another bot asks it | Its own earlier answer | New question after another bot | All | Mean 5-word overlap (answered) |
|---|---|---|---|---|---|---|
| First run | 6/15 | 1/15 | 0/15 | 0/15 | 7/60 (12%) | 0.14 |
| This build | 5/15 | 1/15 | 0/15 | 0/15 | 6/60 (10%) | 0.11 |
| This build + the E2B server's copy block | 4/15 | 0/15 | 0/15 | 0/15 | 4/60 (7%) | 0.04 |

With the copy block, the four that remain share 8 to 13 words with the other bot: names and list items ("National Museum of African American History and...", "olives, sun-dried tomatoes packed in oil") or a date sentence. They slip through because a change in punctuation or capitals breaks the exact token match.

## E2B server switches

The E2B template for this model starts the same `server.py` as BootlegGPT 2 with two extra switches:
- `BG_NO_STAR=1`: every token that holds a single `*` is blocked while sampling; bold `**` stays allowed.
- `BG_NO_COPY=1`: any token that would repeat 8 tokens in a row from another bot's message (the user turns Nexus writes as "Name: text") is blocked. The human's own messages and pasted documents are not affected.

## 8-bit build

Same layout and interface as BootlegGPT 2: per-channel 8-bit ONNX, a float16-KV-cache graph for the E2B server, and the weights split into parts of up to 95 MB.

| File | What it is |
|---|---|
| `onnx/model_quantized.onnx` | Graph (browser-style interface) |
| `onnx/model_quantized_kv16.onnx` | The same network with a float16 KV cache, used by the E2B server. Both graphs read the same weight file. |
| `onnx/model_quantized.onnx_data` | Weights, stored here as parts of up to 95 MB |

Nexus also strips any single `*` from this model's replies, so none can show even if one gets through.

## Limits

- It is still a 774M-parameter model from 2019, and it still makes things up. The voice makes wrong answers sound confident.
- About 1.6 passes over 7,070 training conversations on one L4. The voice is learned; it often opens with "This is a public service announcement regarding..." or a channel name.
- It is meant to be eerie, not scary for real: no gore, no harm instructions.
