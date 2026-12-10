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
*Four real trials from the test set. RWKV-7, an RNN with no attention at all, reads "…capital of Cuba?". One rotation and one scale factor turn its hidden state at "Cuba" into something Llama 3.2 can use. Written over "Bahrain" in Llama's own prompt, it makes Llama answer Havana. The other three are hits picked for illustration; the overall rate is 52%.*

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

**TL;DR:** They don't fail. A fact read out of an RNN or a state-space model, rotated into a transformer, works about as well as a fact read out of a transformer from another lab, *and, measured against each recipient's own ceiling, the same holds the other way round*. As far as this test can see, changing the architecture costs no more than changing the lab.

![Transfer rates, recurrent donors against transformer donors](/assets/img/platos-key-attention/transfer-bars.gif)
*Share of 176 held-out subjects for which the recipient answers for the donor's subject. Red: the donor is an RNN or a state-space model. Blue: the donor is another transformer. Grey: the recipient's own key, the ceiling. Dark ticks: the same rotation fit on shuffled pairs. Details for every row below.*

---

## Two Ways LLMs Can Read a Sentence

![Attention versus recurrence](/assets/img/platos-key-attention/arch.svg)
*In a transformer (left), the state at "Cuba" in every layer is built by attending over all earlier positions. In RWKV and Mamba (right) it is built from the current token and a fixed-size recurrent state carried forward from the previous token. Both keep a residual stream (grey) that each block reads and adds to.*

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
<li><b>Qwen2.5-1.5B</b> base (Q4_K_M, 28 blocks, width 1536), <b>Llama-3.2-1B</b> base (Q8_0, 16 blocks, 2048), <b>Llama-3.1-8B</b> base and Instruct (Q8_0, 32 blocks, 4096). Same files as my earlier fact table, so the rows can be compared directly.</li>
<li>Everything runs in llama.cpp (CUDA build) on a single workstation GPU. A small C++ probe reads and overwrites the <code>l_out-&lt;k&gt;</code> tensor (the residual stream after block <i>k</i>) at one token position, through llama.cpp's eval callback.</li>
</ul>
</div>
</details>

---

## The Setup

I had already replicated the Plato's Key work for transformers: 352 subjects over ten relations (capital, currency, official language, continent, chemical symbol, author, founder, birth country, sport, instrument), split within each relation into 176 training subjects and 176 test subjects.

1. **Capture.** Run each model on "What is the capital of *X*?" (or the relation's own question) and save the residual stream at the last token of *X*, at every layer.
2. **Fit.** On the training subjects only, fit a rotation from the donor's keys to the recipient's: centre both, find the best rotation, add one global scale.
3. **Swap.** For each test subject, take the donor's key, rotate it, and write it over the subject's last token in a recipient prompt about a *different* subject of the same relation (the carrier).
4. **Read.** Does the recipient now answer for the donor's subject?

Strictly it's centring, a rotation and one scale factor (orthogonal Procrustes with a scale), but I'll call the whole thing "the rotation":

$$
\hat{y} = s\,R\,(x - \mu_x) + \mu_y, \qquad R = \arg\min_{R^\top R = I} \lVert (Y - \mu_y) - (X - \mu_x) R^\top \rVert_F
$$

It can only rotate and scale.

Every row gets three controls. The recipient's **own key** for the same subject sets the ceiling. A rotation fit on **shuffled** training pairs, and a **random** vector at the same norm, set the floor. On top of that, the transformer-to-transformer pairs are rerun in the same batch as **yardsticks** for the recurrent rows.

<details>
<summary><strong>Exact prompts, layers, decoding and scoring (Click to expand)</strong></summary>
<div style="padding-left: 20px; margin-top: 10px;">
<ul>
<li><b>Questions.</b> capital "What is the capital of {s}?", currency "What is the currency of {s}?", language "What is the official language of {s}?", birth country "In which country was {s} born?", founder "Who founded {s}?", element "What is the chemical symbol of {s}?", author "Who wrote {s}?", sport "Which sport is {s} famous for?", instrument "Which instrument is {s} famous for playing?", continent "On which continent is {s}?".</li>
<li><b>Base prompt</b>, two-shot: <code>Q: What is the tallest mountain in the world?\nA: Mount Everest\nQ: How many legs does a spider have?\nA: Eight\nQ: {question}\nA:</code></li>
<li><b>Instruct prompt</b>: the model's own chat template around <code>{question} Answer with just the answer.</code> Falcon Mamba Instruct: <code>&lt;|im_start|&gt;user\n … &lt;|im_end|&gt;\n&lt;|im_start|&gt;assistant\n</code>, no system turn. Llama 3.1 Instruct: its standard header with the system block "Cutting Knowledge Date: December 2023 / Today Date: 26 Jul 2024".</li>
<li><b>Split and carriers.</b> Within each relation, half the subjects (fixed seed) fit the rotation; every row is scored on the same 176 test subjects. Each test subject gets a carrier: another test subject of the same relation whose accepted answers don't overlap, picked deterministically.</li>
<li><b>Key.</b> The residual stream at the last token of the subject. The prompt is cut after the subject to find that token in each tokenizer.</li>
<li><b>Rotation.</b> Centred orthogonal Procrustes plus one global scale (the ratio of Frobenius norms), closed form, fit on the training subjects' keys. When widths differ (RWKV 2048, Qwen 1536) the fit is done in the span of the training keys, so the fitted transform has rank at most the number of training subjects.</li>
<li><b>Layers.</b> Recipient layer: where the recipient's own key transfers best on 40 training subjects, scanning every second layer (figure below). Donor layer: the one whose rotation gives the best held-out cosine on an 80/20 split of the training subjects. Chosen layers, donor → recipient: RWKV → Llama L7 → L4, RWKV → Qwen L6 → L6, Llama/Qwen → RWKV L1 → L2, Mamba → Llama L15 → L4, Llama → Mamba base L3 → L10, Llama → Mamba Instruct L3 → L8.</li>
<li><b>Decoding and scoring.</b> Greedy, 12 new tokens. The first line of the answer, lower-cased with accents and punctuation stripped, is a hit if it contains an accepted answer for the <i>donor</i> subject as whole words (element symbols must be the first word).</li>
<li><b>Controls.</b> Own key: the recipient's own key for the test subject. Shuffled: the same fit on shuffled training pairs. Random: a random direction at the norm of the recipient's own key. "Kept" = rotated ÷ own key.</li>
<li><b>Noise.</b> With 176 subjects, one standard error on a rate near 40% is about 3.7 points. Differences under about 8 points between two rows mean nothing on their own.</li>
</ul>
</div>
</details>

---

## Out of the RNN

![RWKV-7 fact transfer](/assets/img/platos-key-attention/rwkv-transfer.png)
*Share of 176 held-out subjects for which the carrier prompt gives the donor subject's answer. Red: the swap crosses architecture. Blue: the transformer-only yardstick from the same run. Grey band: the recipient's own key. The dark tick is the shuffled-rotation control. Random vectors give 3 to 6%.*

**RWKV's keys work in transformers!** Rotated into Llama 3.2, RWKV's key makes Llama answer for the donor's subject 52% of the time. Qwen2.5's key, a *transformer's* key, manages 48%. Into Qwen2.5, RWKV gets 36% and Llama gets 40%. I feel the gaps are well inside the noise. The baseline for both is the recipient's own key: Llama 3.2's own key for the same subject, written into the same carrier prompt, takes over 85% of the time (150 of 176), and Qwen2.5's does the same (also 150 of 176). The shuffled rotation stays at 2 to 3%. Broken down for RWKV into Llama: of the 176 swaps, 52% give the donor subject's answer, 12% still give the answer for the subject the prompt actually asked about (the one whose state was overwritten), and the other 36% give neither.

Going from a transformer *into* RWKV looks worse, at 16 and 18%, but RWKV is hard to overwrite at all. Its *own* key for a subject, written into the carrier prompt, only takes over 40% of the time, against 85% for both transformers. Against that ceiling, the transformers' keys keep 41 to 45% of what's possible (Qwen's key lands 29 times and Llama's 32 times, out of the 71 that RWKV's own key manages). The transformer pairs keep 47 to 56% (70 and 84 hits out of the 150 their own keys manage).

Here's where in the stack each model can be written to:

![Self-swap by depth](/assets/img/platos-key-attention/selfswap-depth.png)
*How often a model's own key, written into a carrier prompt at a given layer, takes over the answer (40 training subjects, every second layer). Circles mark the layer used in the swaps.*

Every model I have tested so far has a window in the first quarter of the stack where a subject's state can be swapped, which is where Plato's Key found it in transformers too. In both Llamas the window shuts around halfway down. Qwen2.5 and both Mambas stay open through the whole scanned range. RWKV peaks at 50% and never gets higher. That peak is 20 of the 40 scan subjects, at the layer used in the swaps; on the 176 test subjects the same layer gives the 40% ceiling above. With only 40 subjects in the scan, the two are within noise of each other.

My guess is that by the time the last subject token arrives, RWKV's recurrent state has already absorbed the earlier subject tokens ("Central African" in "Central African Republic"), and overwriting one position in the residual stream can't reach back into that state. I haven't tested this yet; patching every subject token would.

Another thing is that [RYS](/posts/rys/) works best a bit later in the transformer stack. Maybe we need a certain number of layers (~1/4) to get into 'concept' space, and it's a bit later when the model is actually thinking? It makes sense to me at least.

---

## Mamba, Base and Instruct

Falcon Mamba 7B is a selective state-space model rather than an RNN like RWKV, and it has an Instruct version, so one table can cross architecture *and* post-training.

![Falcon Mamba fact transfer](/assets/img/platos-key-attention/mamba-transfer.png)
*Same measure. Orange rows are Falcon Mamba base ↔ its own Instruct model through a fitted rotation. Shuffled rotations stay at 1 to 3%, random vectors at 2 to 3%.*

Mamba's key in Llama 3.1 base gives the donor's fact 45% of the time, against a ceiling of 95%. Into Llama 3.1 Instruct, keys from Mamba base and Mamba Instruct both give 41%. Llama's keys into Mamba give 29 to 39%. Whether either side was post-trained makes no difference this test can resolve (*more on that in the next post*).

One row is odd. Falcon Mamba base and Falcon Mamba Instruct share almost every weight, yet through a fitted rotation they swap facts only 31 to 39% of the time. That's no better than Mamba and Llama, which share *nothing*. If two near-identical models do this badly, the problem is probably the fitted rotation.

---

## Fitting the Rotation Is the Bottleneck

A base model and its own fine-tune share coordinates, so they don't need a rotation: the base model's key can be written into the Instruct model as is. I ran that with the same test subjects, carriers and layers.

![No rotation versus fitted rotation](/assets/img/platos-key-attention/nomap-vs-fitted.png)
*Same 176 test subjects and carriers as the fitted rows. The dotted line is the recipient's own key.*

With no rotation, the keys are as good as the recipient's own: Falcon Mamba base → Instruct gets 74% (own key 73%), Instruct → base 92% (93%), and Llama 3.1 base → Instruct 93% (94%). Through the fitted rotation, the same three pairs get 31%, 39% and 56%. The fitted rotation itself is losing about half the facts.

### How Much Data Does a Rotation Need?

The rotation is fit on 176 subjects in a space of 2,048 to 4,096 dimensions. 176 points pin down at most a 176-dimensional slice of it; the rest is a guess. To see how much that costs, I refit each rotation on a growing number of subjects and scored it on 70 subjects it never saw:

![Rotation quality against fitting data](/assets/img/platos-key-attention/map-bottleneck.gif)
*Left: held-out cosine between the rotated key and the recipient's true key, at the layers used in the swaps, as the number of fitting subjects grows (mean over 5 random splits of all 352 subjects). Dashed: no rotation at all, for the base → Instruct pairs. Right: the swap rates from the figure above, no rotation against fitted rotation.*

Every curve is still climbing at 282 subjects, which is all this fact set has. For Falcon Mamba base → Instruct, where we know the right answer (*the identity*, which scores 0.97), the fitted rotation only reaches 0.51 at the 176 subjects the swaps used. (The figure further down puts this pair at 0.55. That is the swap run's own score, fit on 141 training subjects and tested on the other 35, a single small split; the 0.51 here is the mean over 5 splits with 70 held out.)

So every transfer rate in this post, and in my earlier transformer tables, is a **lower bound** on what the two models share. Comparing rows is still fair, because every pair gets the same kind of rotation from the same amount of data, and the rotation's errors land on transformers and recurrent models alike. Plot how much of the ceiling each row keeps against how well its rotation fits held-out subjects, and the recurrent rows fall on the same line as the transformer pairs:

![Kept against rotation quality](/assets/img/platos-key-attention/kept-vs-cos.png)
*Each point is one donor → recipient row: my earlier transformer fact table (blue), this post's cross-architecture rows (red) and Falcon Mamba base ↔ Instruct (orange). Dashed: least-squares fit to all rows.*

A swap works about as well as the rotation fits, and the rotation fits about as well across architectures as across labs. I see no extra penalty for changing architecture.

> The rotations are being refit on far more data right now, and the key rows rerun with them. The numbers in this post will go up. The comparisons between rows shouldn't change.

<details>
<summary><strong>The no-rotation control and the data curve (Click to expand)</strong></summary>
<div style="padding-left: 20px; margin-top: 10px;">
<ul>
<li><b>No rotation.</b> Same recipients, layers, test subjects and carriers as the fitted rows. The donor key is taken at the recipient's layer and written in unchanged: no centring, rotation or scale. This is only possible between a base model and its own fine-tune.</li>
<li><b>Data curve.</b> Keys at each pair's swap layers (same layer on both sides for the same-model pairs). For each of 5 seeds, 70 of the 352 subjects are held out and the rotation is fit on the first <i>n</i> of the rest, <i>n</i> = 20 to 282. Score: mean cosine between the centred rotated key and the centred true key of the held-out subjects. "No rotation": the same cosine with the donor key used as is.</li>
<li>This curve is geometric. The swaps themselves have not yet been rerun with rotations fit on more data.</li>
</ul>
</div>
</details>

---

## Where the Shared Space Lives

The swaps use one donor layer and one recipient layer, but a rotation can be fit between *any* pair of layers. Here's every pair, brain-scan style:

![Rotation quality across all layer pairs](/assets/img/platos-key-attention/map-heatmaps.png)
*Held-out cosine of the rotation for every donor layer (x, as a fraction of depth) and recipient layer (y), fit on 141 training subjects and scored on the other 35. Circles: the layers used in the swaps. The recipient layer is picked by what works functionally; the donor layer is the best-cosine one for that recipient layer.*

The six scans look alike. The first few layers of either model align badly; from about a fifth of the way in, almost any layer of one model lines up with almost any layer of the other at about 0.65 to 0.8. RWKV → Llama has the same shape and the same peak (0.82) as the Qwen → Llama yardstick. Llama → RWKV peaks highest of all (0.84). An RNN's middle is no harder to line up with a transformer's than another transformer's middle is.

The best geometric fits sit late in the stack, where swaps no longer work (*see the self-swap figure above*). Same as in my transformer runs: pick the swap layer by what the model *does* with the key, not by the geometry.

---

## Every Relation Crosses

![Per-relation transfer](/assets/img/platos-key-attention/per-relation.png)
*Transfer through the fitted rotation, by relation. Red: RWKV → Llama 3.2, RWKV → Qwen2.5 and Falcon Mamba → Llama 3.1, pooled. Blue: the two small transformer yardsticks. Hatched: shuffled rotation.*

Relations with few possible answers transfer best (continent, currency), as they do between transformers, and the shuffled rotation only scores where guessing is easy (continent, instrument). Author and founder, which need a specific name, are hardest everywhere. No relation transfers between transformers but fails for the recurrent models.

***Try browsing the swaps yourself...***

<div class="widget-container">
  <iframe
    src="{{ '/assets/widgets/platos-key-swaps.html' | relative_url }}"
    style="width:100%; height:470px; border:none; overflow:hidden;"
    scrolling="no"
    title="Browser of every fact swap">
  </iframe>
</div>
*Every test trial for every pair. Red answers are hits for the donor subject. "Unpatched" is the recipient's own answer to the carrier question. T = transformer.*

Some of the misses are near misses: Antigua and Barbuda's key, rotated out of RWKV into a Llama prompt about Ivory Coast, gives Nassau, the capital of the *wrong* island nation.

---

## What This Means

RWKV and Llama were trained by different people, on different corpora, with different tokenizers. One attends over the whole context at every layer; the other carries a fixed-size summary forward and never looks back more than a few tokens. A fact that RWKV has stored at the last token of "Cuba" can be rotated into Llama and read back out as an answer.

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
