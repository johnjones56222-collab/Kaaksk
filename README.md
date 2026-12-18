# BootlegGPT 2

BootlegGPT 2 is BootlegGPT (a GPT-2 Large chat fine-tune, 774M parameters) trained further to answer questions directly and to read up to **8,192 tokens** instead of 1,024. The first BootlegGPT is unchanged and still available.

## What changed

- **Direct answers.** There is no persona and no roleplay setup. The system prompt is: "You are BootlegGPT 2, a helpful AI assistant. Answer the user's questions directly, clearly and accurately."
- **Removed from the training data:**
  - code examples
  - roleplay and persona prompts
  - "I don't know" and "As an AI…" refusals
  - filler openers
- **8K context.**
  - The position table grew from 1,024 to 8,192 rows. Rows 0–1023 were kept as they were, and rows 1024+ start as tiled copies of the original rows.
  - It was trained on long chats and on long documents with a question at the end.
- **Same format and interface.**
  - Same chat tokens: `<|system|>`, `<|user|>`, `<|assistant|>`, `<|end|>`.
  - Same 8-bit ONNX inputs and outputs as BootlegGPT.

## Training

| | |
|---|---|
| Start point | BootlegGPT, with its full-precision weights rebuilt from its 8-bit ONNX file |
| Hardware | Google Colab, 1× NVIDIA L4 (no A100 was available all evening; H100 is not on this account) |
| Time | 84.7 min of training (88 min with evaluation) |
| Steps | 244 optimizer steps, about half of one epoch |
| Tokens | 13.5M tokens read, 5.6M answer tokens trained |
| Settings | Full fine-tune, bf16 autocast, AdamW, peak LR 3e-5 (4× on the position table), cosine schedule; loss only on assistant replies |
| Data (42,185 chats, 27M tokens) | Dolly, No Robots, OASST2, SmolTalk (everyday conversations, magpie-ultra, summarize, LongAlign), UltraChat, synthetic long-document QA, identity examples |

## Evaluation (held-out loss, lower is better)

| Set | Before | After |
|---|---|---|
| Short questions (No Robots test) | 2.56 | 2.34 |
| Long-document QA (6k–24k characters) | 8.06 | 1.06 |
| Long multi-turn chats (UltraChat) | 3.55 | 1.44 |
| Long-context tasks (LongAlign) | 7.50 | 1.88 |

Needle tests went through the E2B server code: a fact was placed inside a long document and asked about at the end.
- 7,613-token prompt, fact at token 1,332: "The access code for the Lindqvist storage room is 4417". The code is right; it left out the floor, which was also asked.
- 5,989-token prompt, fact at token 3,411: "The access code for the Lindqvist storage room is 4417." Correct.

## 8-bit build

The weights are quantized per channel (uint8 with a scale per output column). Per-tensor quantization, which BootlegGPT used, did not work here.
- BootlegGPT 2 started from weights that sit exactly on BootlegGPT's per-tensor grid. Training moved them by far less than one grid step.
- A per-tensor rebuild therefore rounded them straight back. It matched the trained model no better than BootlegGPT's own file did (KL 0.172).
- The per-channel build matches the trained model closely: KL 0.004, with the same top token 98% of the time.

Files:

| File | What it is |
|---|---|
| `onnx/model_quantized.onnx` | Graph used by the browser mode |
| `onnx/model_quantized_kv16.onnx` | The same network with a float16 KV cache, used by the E2B server. Both graphs read the same weight file. |
| `onnx/model_quantized.onnx_data` | 849 MB of weights, stored here as 9 parts of up to 95 MB |

## Group-chat fine-tune (no copying other messages)

The current files are this build. The first build is still in this branch's history and still served to Nexus v37.69.

**The problem.** In a Nexus group chat, other bots' messages reach BootlegGPT 2 as user turns ("Name: text"). It had only been trained on two-party chats. When another bot had already answered, it often repeated that answer, word for word or nearly. Once it started copying, each next copied token had about 86% probability, so a copy ran to the end.

**Test.** 160 held-out group chats (No Robots test prompts) in 4 situations:
- another bot already answered the question
- the human switched to a new question
- another bot asked BootlegGPT a question
- BootlegGPT had answered an earlier question itself

Each situation ran with the browser and the E2B sampler. A reply counts as copied if it shares a run of 8+ words with an earlier message, or 30%+ of its 5-grams.

| Build | Copied replies | Another bot answered first (browser) |
|---|---|---|
| First BootlegGPT 2 | 27 / 160 (17%) | 12 / 20 |
| Round 1 | 17 / 160 (11%) | 9 / 20 |
| **Round 2 (these files)** | **3 / 160 (2%)** | **2 / 20** |

**Round 1** (L4, 25 min, 70 steps, peak LR 1.5e-5) trained on 5,400 generated group chats where the reply answers the latest message in its own words:
- OpenAssistant prompts with several human answers: other bots post some answers, the target is another one
- topic switches
- questions from other bots
- its own earlier answers
- mixed chats

Loss was only on the final reply, which never shares 8+ words with any earlier message. It was mixed with 2,820 chats replayed from the original set.

**Round 2** (L4, 22 min, 62 steps, peak LR 8e-6) used 3,552 new preference pairs.
- The preferred reply is in its own words.
- The rejected reply copies something already in the chat: another bot's answer, the question it was asked, or its own earlier answer. Most copies are whole, some are just the opening.
- Loss: likelihood on the preferred replies and on 1,200 replayed chats, plus DPO (beta 0.1) against round 1.

On 150 held-out pairs:
- Per-token log-prob of continuing a copy fell from -0.36 to -1.41.
- Per-token log-prob of the fresh answer stayed the same (-2.01 to -2.02).

**Cost** (held-out loss, first build, then round 1, then round 2):

| Set | First build | Round 1 | Round 2 |
|---|---|---|---|
| Short questions | 2.344 | 2.344 | 2.361 |
| Long multi-turn chats | 1.440 | 1.444 | 1.467 |
| Long-document QA | 1.059 | 1.061 | 1.106 |
| Long-context tasks | 1.877 | 1.885 | 1.966 |

Needle tests (a fact hidden in a 4K–8K-token document) gave the same results with the first build and round 2: the code was right at 6.2K and 8K tokens, and both missed it with the fact at token 6,357 of 8K.

Averaging round 1 and round 2 weights traded the two effects almost linearly, so the full round-2 weights are used.

## Limits

- It is still a 774M-parameter model from 2019, and it still makes things up. Examples from a greedy run:
  - "15% of 200 is 100"
  - World War II "ended on November 9th 1945"
  - Blue sky explained by "water droplets"
- Training was about half an epoch on a single L4. More steps would likely help, especially on the short-question set, which improved only from 2.56 to 2.34.
- When a user explicitly asks it to pretend (for example, "pretend you are a pirate"), it plays along briefly. It is never given a persona.
- Reading 8K tokens on CPU is slow. In this container (4 CPUs) a 7,600-token prompt took about 2 minutes before the reply started. The 8 vCPU sandbox should take roughly half that.
