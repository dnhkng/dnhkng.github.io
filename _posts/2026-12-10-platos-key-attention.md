---
title: "Plato's Key Doesn't Need Attention"
categories: [LLMs, Research]
tags: [llm, platonic-representation, platos-key, rwkv, mamba, rnn, representation]
math: true
scholar: true
image:
  path: /assets/img/platos-key-attention/swap.png
  hide: true
series: "Plato's Key"
description: "An RNN and a state-space model, with no attention at all, swap facts with transformers through one closed-form rotation, about as well as transformers from different labs swap them with each other."
---


![Facts moved from an RNN into a transformer](/assets/img/platos-key-attention/swap-trials.gif)
*Four real trials from the strictly held-out test set. RWKV-7, an RNN with no attention at all, reads "…capital of Chile?". One closed-form rotation and one scale factor turn its hidden state at "Chile" into something Llama 3.2 can use. Written over "Albania" in Llama's own prompt, it makes Llama answer Santiago. None of these four subjects appeared in the training facts or in any of the 5,000 WikiText anchors used to fit the rotation; the overall transfer rate is 70.5% (124 of 176).*

## Introduction
On the 25th of November, a tweet on [Plato's Key](https://x.com/viviencheng__/status/2125631050319831474) popped up in my feed (*I find following AI researchers on Twitter the most effective tool for keeping up to date*). The animated gif was impressive, and the >10K bookmarks show it's something special. A blog on [Hazy Research](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) published more details, and it's truly fascinating.

They show that if you take the hidden state one LLM builds for a subject, say "France", *apply one rotation and one scale factor*, and drop it into a ***different (!!!)*** LLM, the second model answers questions about France without ever having read the word. The rotation is closed-form, needs no training, and works across labs, training sets and tokenizers.

It's not a *perfect* fit, but across twelve base models from eight families, a median of 41% of facts transferred, against 55% when the recipient uses its own state. This is against an expected *zero*...

If you've read my [LLM Neuroanatomy](/posts/rys/) posts, you'll know why this caught my eye. In [part III](/posts/sapir-whorf/) I showed that the middle layers of five big models organise by *meaning*, not by language or format. Plato's Key says something stronger: different models build the *same* middle, with a twist (*pun intended*).

This is part one of a new series on Plato's Key. And it started with wondering why all twelve of the blog post's models were transformers.

---

## The Architecture Objection

Back in 2024, the [Platonic Representation Hypothesis](https://arxiv.org/abs/2405.07987) proposed that models converge on a shared representation because they are all trained on the *same world*. The standard objection (*there's a whole [debates essay](https://github.com/sophicle/prh-debates) collecting them*) is that the models share a bunch of other stuff too: the same scraped web, the same next-token objective, and the same architecture. Every model in Plato's Key is a derivative of the standard transformer architecture.

A reasonable hypothesis is that this shared Platonic Representation is something magical that only attention builds. That one is nicely testable, as there are language models with no attention at all. **RWKV** and **Mamba** read a sequence once, left to right, and carry a fixed-size state forward that each new token updates. Apart from a short window over the last few tokens (Mamba's small convolution, RWKV's token shift), nothing in them looks back at earlier tokens. If the shared space comes from attention, these models should fall outside it.

**TL;DR:** They don't fail. A fact read out of an RNN or a state-space model, rotated into a transformer, transfers **65–74%** of the time once the rotation is fit at full rank — matching or edging out a transformer from another lab, *and, measured against each recipient's own ceiling, the same holds the other way round*. As far as this test can see, changing the architecture costs no more than changing the lab.

![Transfer rates, recurrent donors against transformer donors](/assets/img/platos-key-attention/transfer-bars.gif)
*Share of 176 strictly held-out subjects for which the recipient answers for the donor's subject. Light bars: rotation fit on 176 training facts only. Solid bars: the same closed-form rotation refit on ~5,000 generic WikiText anchors. Red: crosses architecture. Blue: transformer yardstick. Grey: the recipient's own key, the ceiling. Dark ticks: the same rotation fit on shuffled pairs. All 13 rows (including reverse directions and same-model controls) appear below.*

---

## Two Ways LLMs Can Read a Sentence

![Attention versus recurrence](/assets/img/platos-key-attention/arch.svg)
*In a transformer (left), the state at "Chile" in every layer is built by attending over all earlier positions. In RWKV and Mamba (right) it is built from the current token and a fixed-size recurrent state carried forward from the previous token. Both keep a residual stream (grey) that each block reads and adds to.*

The two non-transformers:

- **RWKV-7 World 1.5B**, a pure RNN: 24 blocks, width 2048, no attention anywhere. Its "time-mix" keeps a matrix-valued state per head, updated with a learned delta rule at each token.
- **Falcon Mamba 7B**, a pure Mamba-1 state-space model: 64 blocks, width 4096, with a released Instruct version. Its mixer keeps a selective SSM state per channel.

The first question is *what* to compare. A transformer's hidden state is easy to point at. An RNN's "memory" is its recurrent state, which has a completely different shape.

But RWKV and Mamba also keep a **residual stream**, just like a transformer: each block reads it, computes something, and adds the result back. For RWKV-7 a block is

$$
\begin{aligned}
x &\leftarrow x + \text{TimeMix}\big(\text{LN}(x)\big) \\
x &\leftarrow x + \text{ChannelMix}\big(\text{LN}(x)\big)
\end{aligned}
$$

and for Mamba it's

$$
x \leftarrow x + \text{Mixer}\big(\text{RMSNorm}(x)\big)
$$

So I read $x$ after a block, at the subject's last token: the same $l_{out}$ tensor I read from the transformers. The recurrent state is a separate tensor inside each block, and I never touch it.

The transformers to compare against are similar-sized ones from my earlier runs (*the write-up of those transformer runs is still to come*): Qwen2.5-1.5B and Llama-3.2-1B for RWKV, and Llama-3.1-8B base and Instruct for Mamba.

<details>
<summary><strong>Models, files and hardware (Click to expand)</strong></summary>
<div style="padding-left: 20px; margin-top: 10px;">
<ul>
<li><b>RWKV-7 World 1.5B</b> (BlinkDL), converted to GGUF at F16. Pretrained on the RWKV World corpus, which mixes some instruction-style text into pretraining. There is no separate instruct model, so it is treated as a base model and gets the base prompt.</li>
<li><b>Falcon Mamba 7B</b> and <b>Falcon Mamba 7B Instruct</b> (TII), Q8_0 GGUF. I checked that the Instruct model descends from the base: matching weight tensors have cosine ≥ 0.9997.</li>
<li><b>Qwen2.5-1.5B</b> base (Q4_K_M, 28 blocks, width 1536), <b>Llama-3.2-1B</b> base (Q8_0, 16 blocks, 2048), <b>Llama-3.1-8B</b> base and Instruct (Q8_0, 32 blocks, 4096).</li>
<li>Everything runs in llama.cpp (CUDA build) on a single workstation GPU. A small C++ probe reads and overwrites the <code>l_out-&lt;k&gt;</code> tensor (the residual stream after block <i>k</i>) at one token position, through llama.cpp's eval callback.</li>
</ul>
</div>
</details>

---

## The Setup

I use 352 fact items across 302 unique subjects and ten relations (capital, currency, official language, continent, chemical symbol, author, founder, birth country, sport, instrument), split **strictly by subject** into 176 training items and 176 test items — so no subject ever appears in training under one relation and in testing under another.

1. **Capture.** Run each model on "What is the capital of *X*?" (or the relation's own question) and save the residual stream at the last token of *X*, at every layer.
2. **Fit.** Find one closed-form rotation from the donor's keys to the recipient's: centre both, solve orthogonal Procrustes, add one global scale. Below I show both the initial fit on the **176 training facts** and a full-rank refit adding **5,000 generic WikiText article titles** (filtered so none of the test subjects appear).
3. **Swap.** For each held-out test subject, take the donor's key, rotate it, and write it over the subject's last token in a recipient prompt about a *different* subject of the same relation (the carrier).
4. **Read.** Does the recipient now answer for the donor's subject?

Strictly it's centring, an orthogonal map (rotation or reflection) and one scale factor, but I'll call the whole thing "the rotation":

$$
\hat{y} = s\,R\,(x - \mu_x) + \mu_y, \qquad R = \arg\min_{R^\top R = I} \lVert (Y - \mu_y) - (X - \mu_x) R^\top \rVert_F
$$

It can only rotate (or reflect) and uniformly scale.

Every row gets two controls alongside the transformer yardsticks. The recipient's **own key** for the same test subject sets the ceiling. The exact same closed-form fit on **shuffled** pairs sets the floor (1 to 4% across every row).

<details>
<summary><strong>Exact prompts, layers, decoding and scoring (Click to expand)</strong></summary>
<div style="padding-left: 20px; margin-top: 10px;">
<ul>
<li><b>Questions.</b> capital "What is the capital of {s}?", currency "What is the currency of {s}?", language "What is the official language of {s}?", birth country "In which country was {s} born?", founder "Who founded {s}?", element "What is the chemical symbol of {s}?", author "Who wrote {s}?", sport "Which sport is {s} famous for?", instrument "Which instrument is {s} famous for playing?", continent "On which continent is {s}?".</li>
<li><b>Base prompt</b>, two-shot: <code>Q: What is the tallest mountain in the world?\nA: Mount Everest\nQ: How many legs does a spider have?\nA: Eight\nQ: {question}\nA:</code></li>
<li><b>Instruct prompt</b>: a chat template around <code>{question} Answer with just the answer.</code> Falcon Mamba Instruct: <code>&lt;|im_start|&gt;user\n … &lt;|im_end|&gt;\n&lt;|im_start|&gt;assistant\n</code>, no system turn. Llama 3.1 Instruct: Llama-3 chat headers with the Llama-3.2 system block ("Cutting Knowledge Date: December 2023 / Today Date: 26 Jul 2024"; Llama 3.1's default GGUF template omits a system turn).</li>
<li><b>Strict subject-disjoint split and carriers.</b> All 352 items span 302 unique subjects (some countries appear across capital, currency, language and continent). Splitting groups by canonical subject name (176 train / 176 test, 0 overlap across relations). Each test item gets a deterministic carrier: another test item of the same relation whose accepted answers don't overlap.</li>
<li><b>WikiText anchors.</b> 5,000 WikiText article titles, filtered to exclude all 302 fact subjects (canonical match; zero overlap with test subjects). Each title is slotted round-robin into the same ten question templates to capture its residual key — no answers are needed. After dropping rare tokenization mismatches, the full-rank refits use 5,140 to 5,176 pairs. As a stricter check, excluding the 33 of 176 test subjects that appear even as a whole-word substring inside any WikiText title (e.g. a country mentioned in an article title) leaves RWKV-7 → Llama 3.2 at 67.1% (143 items, 77% of its 87.4% own-key ceiling).</li>
<li><b>Key.</b> The residual stream at the last token of the subject. The prompt is cut after the subject to find that token in each tokenizer.</li>
<li><b>Rotation.</b> Centred orthogonal Procrustes (allowing reflections, $\det R = \pm 1$) plus one global scale, solved in closed form via SVD in the span of the centred fitting keys. When $n &lt; d$ (176 facts in $d = 1536\text{–}4096$), the fitted map has rank at most $n - 1$ and projects away components outside the training span. When $n &gt; d$ (~5,150 anchors), it recovers a full-rank orthogonal map ($R^\top R = I$ for equal widths; semi-orthogonal with projected-norm scale $\lVert Y_c \rVert_F / \lVert X_c A \rVert_F$ when widths differ, e.g. RWKV 2048 ↔ Qwen 1536).</li>
<li><b>Layers.</b> Recipient layer: where the recipient's own key transfers best on 40 training subjects, scanning every second layer (figure below). Donor layer: best held-out cosine on a subject-disjoint 80/20 split of the training items. Chosen layers, donor → recipient: RWKV → Llama L7 → L4, RWKV → Qwen L6 → L6, Llama/Qwen → RWKV L1 → L2, Mamba → Llama L15 → L4, Llama → Mamba base L3 → L10, Llama → Mamba Instruct L3 → L8.</li>
<li><b>Decoding and scoring.</b> Greedy, 24 new tokens. The first line of the answer, lower-cased with accents and punctuation stripped, is a hit if it contains an accepted answer for the <i>donor</i> subject as whole words (element symbols must be the first word, or follow "symbol of/for … is").</li>
<li><b>Controls.</b> Own key: the recipient's own key for the test subject. Shuffled: the exact same fit on shuffled pairs. "Kept" = rotated ÷ own key.</li>
<li><b>Noise.</b> With 176 subjects, one standard error on a rate near 65% is about 3.6 points. Differences under about 7 points between two rows mean nothing on their own.</li>
</ul>
</div>
</details>

---

## Out of the RNN

![RWKV-7 fact transfer](/assets/img/platos-key-attention/rwkv-transfer.png)
*Share of 176 strictly held-out subjects for which the carrier prompt gives the donor subject's answer. Light bars: 176-fact fit. Solid bars: 5,000-anchor full-rank refit. Red: crosses architecture. Blue: transformer yardstick. Grey band: the recipient's own key. Dark tick: shuffled-pair rotation (1 to 4%).*

**RWKV's keys work in transformers!** With the 5,000-anchor rotation into Llama 3.2, RWKV's key makes Llama answer for the donor's subject **70.5%** of the time (124 of 176). Qwen2.5's key, a *transformer's* key, manages **65.9%** (116 of 176). Into Qwen2.5, RWKV and Llama 3.2 tie at **58.5%** (103 of 176). The gaps are inside the noise. The baseline for both is the recipient's own key: Llama 3.2's own key takes over **89.2%** of the time (157 of 176), and Qwen2.5's manages **88.1%** (155 of 176), so RWKV keeps **66 to 79%** of each transformer's ceiling while the shuffled rotation stays at 2 to 4%. Broken down for RWKV into Llama: of the 176 swaps, 70.5% (124) give the donor subject's answer, 12.5% (22) still answer for the carrier subject the prompt actually asked about, and the remaining 17.0% (30) give neither.

Going from a transformer *into* RWKV looks worse in raw terms, at **18.8%** (Qwen2.5, 33 hits) and **16.5%** (Llama 3.2, 29 hits), but RWKV is hard to overwrite at all. Its *own* key for a subject, written into the carrier prompt, only takes over **35.8%** of the time (63 of 176), against 88–89% for both transformers. Against that ceiling, the transformers' keys keep **46 to 52%** of what's possible.

Here's where in the stack each model can be written to:

![Self-swap by depth](/assets/img/platos-key-attention/selfswap-depth.png)
*How often a model's own key, written into a carrier prompt at a given layer, takes over the answer (40 training subjects, every second layer). Circles mark the layer used in the swaps.*

Every model I have tested so far has a window in the first quarter of the stack where a subject's state can be swapped, which is where Plato's Key found it in transformers too. In both Llamas the window shuts around halfway down. Qwen2.5 and both Mambas stay open through the whole scanned range. RWKV peaks at 50% (20 of 40 scan subjects at L2) and never gets higher; on the 176 held-out test subjects the same layer gives the 35.8% ceiling above.

My guess is that by the time the last subject token arrives, RWKV's recurrent state has already absorbed the earlier subject tokens ("Central African" in "Central African Republic"), and overwriting one position in the residual stream can't reach back into that state. I haven't tested this yet; patching every subject token would.

Another thing is that [RYS](/posts/rys/) works best a bit later in the transformer stack. Maybe we need a certain number of layers (~1/4) to get into 'concept' space, and it's a bit later when the model is actually thinking? It makes sense to me at least.

---

## Mamba, Base and Instruct

Falcon Mamba 7B is a selective state-space model rather than an RNN like RWKV, and it has an Instruct version, so one table can cross architecture *and* post-training.

![Falcon Mamba fact transfer](/assets/img/platos-key-attention/mamba-transfer.png)
*Same measure. Orange rows are same-model controls (base ↔ own Instruct) through a fitted rotation. Shuffled rotations stay at 1.7 to 3.4%.*

At full rank, Falcon Mamba's key in Llama 3.1 Instruct gives the donor's fact **73.9%** of the time (130 of 176, **79%** of Llama Instruct's 93.2% ceiling), and **64.8%** in Llama 3.1 base (114 of 176, 69% of its 94.3% ceiling). Going the other way, Llama 3.1 base into Falcon Mamba reaches **56.8%** in Mamba base (65% of ceiling) and **52.8%** in Mamba Instruct (72% of Mamba Instruct's 73.9% ceiling). Whether the recipient was post-trained makes little difference (*more on post-training in the next post*).

Look closely at the light bars, though — the initial fits on 176 training facts. On 176 facts, Falcon Mamba base and Falcon Mamba Instruct — two models that share almost every weight — swapped facts only **20.5% to 25.6%** of the time, *worse* than Mamba into Llama! If two near-identical models collapse like that, the bottleneck isn't the models; it's the fitted rotation.

---

## Fitting the Rotation Is the Bottleneck

A base model and its own fine-tune share coordinates, so they don't need a rotation: the base model's key can be written into the Instruct model as is. I ran that no-rotation control on the exact same 176 test subjects, carriers and layers.

![No rotation versus fitted rotation](/assets/img/platos-key-attention/nomap-vs-fitted.png)
*Identical 176 strictly held-out test subjects, carriers and layers. Dotted line: recipient's own key. Grey: 176-fact fit. Orange: 5,000-anchor refit. Blue: no rotation (donor key written unchanged).*

With no rotation, the keys are as good as the recipient's own: Falcon Mamba base → Instruct gets **77.3%** (own key 73.9%), Instruct → base **87.5%** (88.1%), and Llama 3.1 base → Instruct **91.5%** (93.2%). Through the 176-fact fitted rotation, the same three pairs collapse to **20.5%**, **25.6%**, and **53.4%**.

Refitting the exact same closed-form Procrustes map on ~5,000 generic WikiText anchors completely eliminates that gap: the three same-model pairs jump to **76.1%**, **88.6%**, and **92.0%** — within a point of no-rotation identity and the recipient's own key.

### Why 176 Facts Wasn't Enough

The original rotation was fit on 176 subjects in a space of 1,536 to 4,096 dimensions. 176 centred points span at most a 175-dimensional slice of that space, so a low-rank fit projects away every component orthogonal to the training span. For Falcon Mamba ($d = 4096$), that shrinks a held-out key's centred norm down to **0.44–0.56×** of its true length — preserving coarse semantic neighbourhoods (*Lima* for Chile, *Yen* for South Korea, *Bram Stoker* for Frankenstein, *Na* for potassium) while erasing the fine-grained coordinates that distinguish one entity from its neighbours.

![Rotation quality and swap jump against fitting data](/assets/img/platos-key-attention/map-bottleneck.gif)
*Left: held-out cosine as the number of fitting keys grows from 20 to 282 (mean over 5 strictly subject-disjoint splits) and jumps to ~5,150 anchors. Dashed: no rotation at all for the base → Instruct pairs. Right: same-model base ↔ Instruct swap rates surging from the 176-fact fit to the 5,000-anchor refit, closing the gap to no-rotation identity.*

Two things jump out from this plot:

1. **Same-model pairs hit the identity ceiling.** At $n = 176$, Falcon Mamba base → Instruct only reaches a held-out cosine of **0.44** (still climbing at 0.49 at $n = 282$). At $n = 5,140$, its held-out cosine hits **0.97** — right on the 0.97 no-rotation line — and Llama 3.1 base → Instruct hits **0.96** (slightly above its 0.93 no-rotation cosine because Procrustes removes the small fine-tuning drift).
2. **Cross-architecture swaps still double even when global cosine barely moves.** For RWKV-7 → Llama 3.2 (cosine `0.62 → 0.63`) and Falcon Mamba → Llama 3.1 (`0.51 → 0.48`), adding 5,000 anchors barely nudges the global cosine, yet live swap accuracy jumps **+27 to +44 points** (`43.2% → 70.5%`, `29.5% → 73.9%`). That's the norm shrinkage disappearing: going from $n = 176$ to $n \approx 5,150$ restores centred test norms from `0.56–0.74×` back to `0.86–0.99×`, keeping the fine-grained entity signal alive instead of projecting it to zero.

### Does the Rotation Just Memorise the Answer Family?

There's a sharp objection to check here. Suppose you withhold an entire *answer family* — say, every country fact (capital, currency, language, continent) — from the alignment fit, and test on country swaps. If the rotation is only memorising a country subspace instead of finding a genuine global alignment between the two models, transfer should collapse.

I tested this directly on all 75 held-out country test items (20 capitals among them) across three pairs: RWKV-7 → Llama 3.2, Qwen2.5 → Llama 3.2, and Falcon Mamba → Llama 3.1.

![Answer-family holdout test](/assets/img/platos-key-attention/holdout-family.png)
*Live swap accuracy on 75 strictly held-out country facts (capital, currency, language, continent; 20 capitals in parentheses). Top three rows per panel: low-rank fits on the fact set. Bottom three rows: fits on generic WikiText titles only (zero facts from any relation), progressively withholding the capital template and all four country templates.*

The result splits cleanly in two:

- **On a low-rank fit ($n = 101 \ll d$), holding out the country family *does* break transfer — for transformers and recurrent models alike.** Dropping all 4 country relations from the 176-fact fit drops country transfer from 60% → **27%** for RWKV-7 → Llama 3.2, 43% → **24%** for Qwen2.5 → Llama 3.2, and 43% → **15%** for Falcon Mamba → Llama 3.1. With only 101 vectors in a 2,048–4,096D space, removing all countries removes the country directions from the 100-D training span.
- **At full rank, holding out all facts — and even all country question templates — barely leaves a dent.** Fitting the rotation on **generic WikiText titles only** (zero facts from any of the 10 relations) with all 4 country templates withheld ($n \approx 3,000$ non-country prompts) transfers held-out country facts at **78.7%** for RWKV-7 → Llama 3.2 (capitals 55%), **76.0%** for Qwen2.5 → Llama 3.2 (capitals 55%), and **73.3%** for Falcon Mamba → Llama 3.1 (capitals 50%), against 1–8% shuffled and 92–96% own-key ceilings.

So the answer-family collapse is a low-rank artefact, not a shortcut in the shared space: once enough diverse anchors pin down the full orthogonal map, it generalises straight across unseen entity types and unseen question templates.

### Is It Just Text Co-Occurrence or Coarse Cluster Statistics?

A sharp follow-up critique asks whether the 3,000 non-country WikiText anchors are merely aligning static text co-occurrence or coarse geographic clusters — and whether any causally steerable entity signal survives once those coarser axes are stripped or scrambled. Testing both controls on the exact same `wiki_only_no_country` holdout ($n \approx 3,000$, zero facts, zero country templates) into Llama 3.2 `L4` (`self` = **92.0%** all 4 country relations / **80.0%** capitals):

| Control (exact same `wiki_no_country` holdout) | RWKV-7 → Llama 3.2 | Qwen2.5 → Llama 3.2 | `self` ceiling |
|---|---:|---:|---:|
| **Full mid-layer swap** (`RWKV-7 L7` / `Qwen2.5 L23`) | **78.7%** *(55% cap)* | **76.0%** *(55% cap)* | 92.0% *(80%)* |
| Pure lexical char n-gram TF-IDF SVD(512) (no NN) | 13.3% *(0% cap)* | 13.3% *(0% cap)* | — |
| Static Llama-3 `L0 embed_tokens` (0 layers) | 41–45% *(20% cap)* | 41–44% *(20% cap)* | — |
| Early `RWKV-7 L2` | 53.3% *(25% cap)* | — | — |
| **Scramble top-32 PCs** *(35% of anchor variance)* | **69.3%** *(35% cap)* | **58.7%** *(50% cap)* | 86–88% *(75–80%)* |
| **Scramble top-64 PCs** *(47% of anchor variance)* | **58.7%** *(35% cap)* | **36.0%** *(20% cap)* | 78.7% *(65%)* |
| **Strip top-64 static-`L0`-predicted dims → carrier** | **68.0%** *(40% cap)* | **49.3%** *(30% cap)* | — |
| Scramble top-128 PCs *(61% of anchor variance)* | 21.3% *(10% cap)* | 9.3% *(0% cap)* | 39–40% *(25%)* |

Two takeaways stand out:
- **Static co-occurrence isn't close to enough.** Pure lexical TF-IDF gets 13% (0% capitals), and even Llama-3's *own* uncontextualized `L0` embedding table tops out at 45% (20% capitals) — 33 points behind a pure RNN's mid-layer state (`78.7%`).
- **A strong, causally steerable residual survives stripping nearly half the variance.** Scrambling the top-64 anchor PCs (47% of total variance) or reverting the top-64 `L0`-predicted directions back to the carrier still leaves **59–68%** live transfer out of RWKV-7 (**75%** of Llama's own residual ceiling, and 8/8 on same-continent swaps). Past `k = 128`, both `self` and cross-model donors fall off together — and surprisingly, the pure RNN (`RWKV-7`) retains *more* of that deep entity residual than `Qwen2.5`. What these controls still cannot rule out is higher-order shared-corpus statistics across English web text — the *data* objection noted at the end of this post, which requires disjoint-corpus twins.

<details>
<summary><strong>The no-rotation control, data curve and holdout test (Click to expand)</strong></summary>
<div style="padding-left: 20px; margin-top: 10px;">
<ul>
<li><b>No rotation.</b> Same recipients, layers, 176 test subjects and carriers as the fitted rows. The donor key is taken at the recipient's layer and written in unchanged: no centring, rotation or scale. Only possible between a base model and its own fine-tune.</li>
<li><b>Data curve.</b> Keys at each pair's swap layers (same layer on both sides for same-model pairs). For each of 5 seeds, 70 items are held out strictly by subject and the rotation is fit on the first <i>n</i> of the rest, <i>n</i> = 20 to 282. Score: mean cosine between the centred rotated key and the centred true key of the held-out items. The rightmost points show the full-rank 5,000-anchor test cosine on the 176-item test set.</li>
<li><b>Answer-family holdout.</b> Test set: all 75 country items in the 176-item test split (20 capital, 21 currency, 18 language, 16 continent). "WikiText only · no country tmpls" fits Procrustes exclusively on WikiText anchor titles slotted into the 6 non-country templates (birth country, founder, element, author, sport, instrument; <i>n</i> = 2,987–3,000), with zero fact subjects and zero country-relation prompts in the fit.</li>
<li><b>Co-occurrence &amp; coarse-residual controls.</b> Fit on the exact same <i>n</i> = 2,987–3,000 <code>wiki_only_no_country</code> anchors. Static <code>L0</code> uses Llama-3's uncontextualized <code>embed_tokens</code> (last subject token and mean-pooled subject tokens, zero transformer layers). Coarse-PC scrambling fits PCA on the 3,000 Llama 3.2 <code>L4</code> anchors and replaces the mapped vector's top-<i>k</i> coordinates with a random other country's (or the carrier's) top-<i>k</i> coordinates, leaving only the orthogonal residual <i>k..d</i> from the donor. <code>post_L0_resid_64</code> similarly reverts the top-64 subspace linearly predicted by static <code>L0</code> back to the carrier.</li>
</ul>
</div>
</details>

---

## Where the Shared Space Lives

The swaps use one donor layer and one recipient layer, but a rotation can be fit between *any* pair of layers. Here's every pair, brain-scan style:

![Rotation quality across all layer pairs](/assets/img/platos-key-attention/map-heatmaps.png)
*Held-out cosine of the rotation for every donor layer (x, as a fraction of depth) and recipient layer (y), fit and scored on a strictly subject-disjoint 80/20 split of the 176 training facts. Cyan rings: the layers used in the swaps. The recipient layer is picked by what works functionally; the donor layer is the best-cosine one for that recipient layer.*

The six scans look alike. The first few layers of either model align badly; from about a fifth of the way in, almost any layer of one model lines up with almost any layer of the other at about 0.60 to 0.80. RWKV → Llama has the same shape and the same peak (**0.78**) as the Qwen → Llama yardstick (**0.78**). Llama → RWKV peaks highest of all (**0.81**), and Falcon Mamba → Llama reaches **0.80**. An RNN's or SSM's middle is no harder to line up with a transformer's than another transformer's middle is.

The best geometric fits sit late in the stack, where swaps no longer work (*see the self-swap figure above*). Same as in my transformer runs: pick the swap layer by what the model *does* with the key, not by the geometry.

---

## Every Relation Crosses

![Per-relation transfer](/assets/img/platos-key-attention/per-relation.png)
*Transfer through the 5,000-anchor fitted rotation, by relation. Red: RWKV → Llama 3.2, RWKV → Qwen2.5, and Falcon Mamba → Llama 3.1 (base and Instruct), pooled. Blue: the two small transformer yardsticks (Qwen2.5 ↔ Llama 3.2). Dark base: shuffled rotation (0 to 9%). Dashed: cross-architecture own-key ceiling.*

At full rank, every relation transfers strongly out of the recurrent models — and pooled cross-architecture donors match or beat the transformer yardsticks on 8 of the 10 relations. Continents hit **100%** (64 of 64), chemical symbols **94%** (68 of 72), languages **90%** (65 of 72), and currencies **79%** (66 of 84). Even relations that need a specific proper name now cross reliably: founders reach **61%**, capitals **59%**, and authors **47%**, while the shuffled rotation stays at 0 to 9%.

***Try browsing the swaps yourself...***

<div class="widget-container">
  <iframe
    src="{{ '/assets/widgets/platos-key-swaps.html' | relative_url }}"
    style="width:100%; height:470px; border:none; overflow:hidden;"
    scrolling="no"
    title="Browser of every fact swap">
  </iframe>
</div>
*Every strictly held-out test trial for every pair. Toggle between the 5,000-anchor full-rank fit and the 176-fact low-rank fit to see coarse guesses sharpen into exact hits. Red answers are hits for the donor subject. "Unpatched" is the recipient's own answer to the carrier question. T = transformer.*

Some of the remaining misses are still telling near misses: Dominican Republic's key, rotated out of RWKV-7 into a Llama 3.2 prompt about the United Arab Emirates, gives *Havana* — the capital of the *wrong* Caribbean island nation.

---

## What This Means

RWKV and Llama were trained by different people, on different corpora, with different tokenizers. One attends over the whole context at every layer; the other carries a fixed-size summary forward and never looks back more than a few tokens. A fact that RWKV has stored at the last token of "Chile" can be rotated into Llama — using a closed-form map fit on generic WikiText titles that never mentioned Chile — and read back out as "Santiago".

***Whatever the shared space is, attention doesn't build it.***

This isn't the first hint. [Wang et al. (2025)](https://arxiv.org/abs/2410.06672) found that sparse-autoencoder features of Mamba and transformer models largely match. [Paulo, Marshall and Belrose (2024)](https://arxiv.org/abs/2404.05971) showed that steering vectors and the tuned lens, developed on transformers, also work inside Mamba and RWKV. [Sharma, Atkinson and Bau (2024)](https://arxiv.org/abs/2404.03646) found that Mamba stores facts in places much like a transformer's. [Kotama et al. (2026)](https://arxiv.org/abs/2609.38261) stitched RWKV and Pythia together through a trained 268M-parameter adapter.

This post answers the *architecture* objection to the Platonic Representation Hypothesis. It doesn't touch the *data* objection, and it doesn't train an adapter; it sticks with the simple (*and mind-blowing*) rotation and scaling. Every model here read much the same internet, and apart from the two Instruct models, every model here is a *base* model.

However, models we actually *use* have passed through lab-specific (*and highly secretive*) instruction tuning, preference training, RLHF/RLVR, and for some labs, a pass that decides which *subjects they will discuss at all*. If post-training rebuilt the middle of the network, Plato's Key would only be a fact about pretraining. Part two in this series tests censorship through the lens of Plato's Key.

---

## Citing This Work

```bibtex
@misc{ng2026platoattention,
  title  = {Plato's Key Doesn't Need Attention},
  author = {Ng, David Noel},
  year   = {2026},
  month  = {December},
  url    = {https://dnhkng.github.io/posts/platos-key-attention/}
}
```
{: .nolineno }
