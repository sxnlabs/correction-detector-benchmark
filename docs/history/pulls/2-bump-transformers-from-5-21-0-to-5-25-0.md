# Bump transformers from 5.21.0 to 5.25.0

Pull request #2

- Auteur : dependabot
- État : MERGED
- Créée : 2026-12-22T06:21:56Z
- Mise à jour : 2026-12-23T05:01:44Z
- Fermée : 2026-12-23T05:01:36Z
- Fusionnée : 2026-12-23T05:01:36Z
- Fusionnée par : 4e4c52
- Branche : `dependabot/uv/transformers-5.25.0` vers `main`
- Commit de fusion : `0edde4833050dc8291cb80c9d245ce4237b2934e`
- Checks : aucun
- Labels : dependencies, python:uv
- URL d'origine : https://github.com/sxnlabs/correction-detector-benchmark/pull/2
- Réactions : 👍 chatgpt-codex-connector

## Description

Bumps [transformers](https://github.com/huggingface/transformers) from 5.21.0 to 5.25.0.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/huggingface/transformers/releases">transformers's releases</a>.</em></p>
<blockquote>
<h1>Release v5.25.0</h1>
<h2>New Model additions</h2>
<h3>Ergo</h3>
<!-- raw HTML omitted -->
<p>Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.</p>
<p><strong>Links:</strong> <a href="https://huggingface.co/docs/transformers/main/en/model_doc/ergo">Documentation</a> | <a href="https://huggingface.co/Amazon-FMR/Ergo">Model weights</a> | <a href="https://www.aboutamazon.com/amazon-ergo">Official Post</a></p>
<ul>
<li>Add new model Ergo (<a href="https://redirect.github.com/huggingface/transformers/issues/51575">#51575</a>) by <a href="https://github.com/jfc4050"><code>@​jfc4050</code></a> in <a href="https://redirect.github.com/huggingface/transformers/pull/51575">#51575</a></li>
</ul>
<h3>Kolibri1_1</h3>
<!-- raw HTML omitted -->
<p>Kolibri 1.1 is Aleph Alpha's successor to Kolibri 1. It is a causal language model that keeps the mixture-of-experts layers and sliding-window attention layers of Kolibri 1, and uses dense MLPs in its first two layers. Every fifth layer is an &quot;indexed_attention&quot; layer that sparsely attends to the whole context. Each query sees the first 8 tokens, the 128 most recent tokens, and the 2048 highest-scoring other keys. Keys and values are rounded to NVFP4. The Transformers version is a reference implementation that supports only the eager and SDPA attention implementations.</p>
<p><strong>Links:</strong> <a href="https://huggingface.co/docs/transformers/main/en/model_doc/kolibri1_1">Documentation</a></p>
<ul>
<li>Add kolibri 1.1 (<a href="https://redirect.github.com/huggingface/transformers/issues/51176">#51176</a>) by <a href="https://github.com/Cyrilvallez"><code>@​Cyrilvallez</code></a> in <a href="https://redirect.github.com/huggingface/transformers/pull/51176">#51176</a></li>
</ul>
<h3>MiniCPM5-15B-A2.5B</h3>
<p>MiniCPM5-15B-A2.5B is a decoder-only mixture-of-experts language model with 15 billion total parameters and 2.5 billion active parameters per token. It uses gated grouped-query attention. The first decoder layer has a dense feed-forward network, and each later layer combines a shared expert with 16 routed experts selected from 160 per token.</p>
<p><strong>Links:</strong> <a href="https://huggingface.co/docs/transformers/main/en/model_doc/minicpm5_moe">Documentation</a></p>
<ul>
<li>Add MiniCPM5-15B-A2.5B support (<a href="https://redirect.github.com/huggingface/transformers/issues/51218">#51218</a>) by <a href="https://github.com/cyxu0401"><code>@​cyxu0401</code></a> in <a href="https://redirect.github.com/huggingface/transformers/pull/51218">#51218</a></li>
</ul>
<h3>PI0.5</h3>
<p>PI0.5 is a vision-language-action model for robot manipulation from Physical Intelligence. It keeps the PI0 layout: a PaliGemma backbone reads the camera images and the prompt, and a smaller Gemma action expert predicts a chunk of actions with flow matching. Compared to PI0, the robot state is discretized into 256 bins and written into the text prompt rather than projected into the action expert, and the action expert receives the denoising timestep through adaptive RMS norms.</p>
<p><strong>Links:</strong> <a href="https://huggingface.co/docs/transformers/main/en/model_doc/pi05">Documentation</a> | <a href="https://arxiv.org/abs/2504.16054">Paper</a></p>
<ul>
<li>Add pi05 (<a href="https://redirect.github.com/huggingface/transformers/issues/50161">#50161</a>) by <a href="https://github.com/molbap"><code>@​molbap</code></a> in <a href="https://redirect.github.com/huggingface/transformers/pull/50161">#50161</a></li>
</ul>
<h3>Param2Moe</h3>
<p>Param2Moe is the architecture behind Param-2-17B-MoE-A2.4B, a Mixture of Experts language model from BharatGen AI. It has 17B total parameters, with 2.4B active per token, and supports English, Hindi, and 21 Indian languages. It uses grouped-query attention with QK normalization and full rotary position embeddings. Its hybrid MoE design has a dense first layer, then routes each token to 6 of 64 experts plus 2 always-active shared experts, using sigmoid routing with expert bias correction. The architecture is the same as GLM-4-MoE, so the auto classes load it with the GLM-4-MoE implementation and only the config is specific to Param2Moe.</p>
<p><strong>Links:</strong> <a href="https://huggingface.co/docs/transformers/main/en/model_doc/param2moe">Documentation</a></p>
<ul>
<li>Add support for BharatGen's Param2MoE model architecture (<a href="https://redirect.github.com/huggingface/transformers/issues/46395">#46395</a>) by <a href="https://github.com/bhargav-patel-29"><code>@​bhargav-patel-29</code></a> in <a href="https://redirect.github.com/huggingface/transformers/pull/46395">#46395</a></li>
</ul>
<h3>LLaVA-OneVision-1.5</h3>
<p>LLaVA-OneVision-1.5 is a vision-language model that pairs a native-resolution vision encoder with a Qwen3 language backbone. The vision encoder adds a learned class token to each image, applies full attention, removes the class token, and merges spatial patches into visual features for the language model, which uses standard one-dimensional rotary positions over the combined image and text sequence. The accompanying paper presents an open framework for training vision-language models from scratch at reduced cost. It reports that the 8B model exceeds Qwen2.5-VL-7B on 18 of 27 benchmarks and the 4B model exceeds Qwen2.5-VL-3B on all 27. Transformers supports the 4B and 8B Instruct checkpoints.</p>
<p><strong>Links:</strong> <a href="https://huggingface.co/docs/transformers/main/en/model_doc/llava_onevision1_5">Documentation</a> | <a href="https://arxiv.org/abs/2509.23661">Paper</a></p>
<ul>
<li>Add LLaVA-OneVision-1.5 model and related configurations (<a href="https://redirect.github.com/huggingface/transformers/issues/41095">#41095</a>) by <a href="https://github.com/g1050"><code>@​g1050</code></a> in <a href="https://redirect.github.com/huggingface/transformers/pull/41095">#41095</a></li>
</ul>
<!-- raw HTML omitted -->
</blockquote>
<p>... (truncated)</p>
</details>
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/huggingface/transformers/commit/100a003cfc8854ef2d743c259304ae05d4b97b1e"><code>100a003</code></a> v5.25.0</li>
<li><a href="https://github.com/huggingface/transformers/commit/0b4b380580e173ce236d92fa0896e7932cc2cc37"><code>0b4b380</code></a> Add new model Ergo (<a href="https://redirect.github.com/huggingface/transformers/issues/51575">#51575</a>)</li>
<li><a href="https://github.com/huggingface/transformers/commit/e085c33b2e141a9f677cc1507822489768cb6e02"><code>e085c33</code></a> Fix GemmaQuantizer loading for multi-scale embedding_scale (<a href="https://redirect.github.com/huggingface/transformers/issues/51577">#51577</a>)</li>
<li><a href="https://github.com/huggingface/transformers/commit/510d6978e467d827d2b47d79430a8430eca22817"><code>510d697</code></a> Fix the image address in the Sapiens2 examples (<a href="https://redirect.github.com/huggingface/transformers/issues/51553">#51553</a>)</li>
<li><a href="https://github.com/huggingface/transformers/commit/6498e2618476c035fe302a2ebdf2ac5a4f510ada"><code>6498e26</code></a> [docs] Remove older translations (<a href="https://redirect.github.com/huggingface/transformers/issues/51533">#51533</a>)</li>
<li><a href="https://github.com/huggingface/transformers/commit/f7c6f2f735a85e648ded354fc5c14a39eb7da53a"><code>f7c6f2f</code></a> Fix flaky hy_v4_vl backend equivalence test with Pillow 13 (<a href="https://redirect.github.com/huggingface/transformers/issues/51585">#51585</a>)</li>
<li><a href="https://github.com/huggingface/transformers/commit/dabbc452e95242713a0d73388a83bc7f380b7a33"><code>dabbc45</code></a> [docs] Fix the SAM <code>post_process_masks</code> calls in the mask generation guide (#...</li>
<li><a href="https://github.com/huggingface/transformers/commit/cf46cc28caff01dcb776b14941e8973609c01687"><code>cf46cc2</code></a> [docs] Fix the custom loss function and eval examples in the Trainer features...</li>
<li><a href="https://github.com/huggingface/transformers/commit/a57664c34396880c01fddf02e79200a0054585af"><code>a57664c</code></a> docs: use Int4WeightOnlyConfig in torchao quantization examples (<a href="https://redirect.github.com/huggingface/transformers/issues/51096">#51096</a>) (<a href="https://redirect.github.com/huggingface/transformers/issues/51">#51</a>...</li>
<li><a href="https://github.com/huggingface/transformers/commit/af8fb3cb6735963c16fcbd8d20f78b3d29969181"><code>af8fb3c</code></a> Fix Gemma4 KV-shared input slicing when per_layer_inputs is None (<a href="https://redirect.github.com/huggingface/transformers/issues/51578">#51578</a>)</li>
<li>Additional commits viewable in <a href="https://github.com/huggingface/transformers/compare/v5.21...v5.25.0">compare view</a></li>
</ul>
</details>
<br />


[![Dependabot compatibility score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=transformers&package-manager=uv&previous-version=5.21.0&new-version=5.25.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)

Dependabot will resolve any conflicts with this PR as long as you don't alter it yourself. You can also trigger a rebase manually by commenting `@dependabot rebase`.

[//]: # (dependabot-automerge-start)
[//]: # (dependabot-automerge-end)

---

<details>
<summary>Dependabot commands and options</summary>
<br />

You can trigger Dependabot actions by commenting on this PR:
- `@dependabot rebase` will rebase this PR
- `@dependabot recreate` will recreate this PR, overwriting any edits that have been made to it
- `@dependabot show <dependency name> ignore conditions` will show all of the ignore conditions of the specified dependency
- `@dependabot ignore this major version` will close this PR and stop Dependabot creating any more for this major version (unless you reopen the PR or upgrade to it yourself)
- `@dependabot ignore this minor version` will close this PR and stop Dependabot creating any more for this minor version (unless you reopen the PR or upgrade to it yourself)
- `@dependabot ignore this dependency` will close this PR and stop Dependabot creating any more for this dependency (unless you reopen the PR or upgrade to it yourself)
You can disable automated security fix PRs for this repo from the [Security Alerts page](https://github.com/sxnlabs/correction-detector-benchmark/network/alerts).

</details>

## Commentaires

**4e4c52** (2026-12-22T07:07:05Z)

@codex review

**chatgpt-codex-connector** (2026-12-22T07:07:19Z)

<!-- codex-pull-request-review-summary -->
<!-- codex-review-state:v1 {"code_review":{"commit_sha":"add5ded510d5e860423ca4d1c3abe1e73f6e7e1b","has_any_findings":false,"has_unresolved_findings":false,"status":"completed"},"security_review":{"commit_sha":null,"has_any_findings":null,"has_unresolved_findings":null,"status":null}} -->

<details>
<summary><strong>Codex Review Summary</strong>: ✅ Completed</summary>

This comment shows the latest Codex review activity on this pull request.

| Review | Status | Commit | Review trigger |
| --- | --- | --- | --- |
| 📝 **Code Review** | ✅ **Completed** <relative-time datetime="2026-12-22T07:08:05.427745Z">2026-12-22T07:08:05.427745Z</relative-time> | `add5ded` | Manual request |



<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review" or "@codex security review".

Codex reacts with 👀 while any review is running, comments if it has suggestions, and reacts with 👍 once all reviews finish with no findings.

</details>

</details>

**chatgpt-codex-connector** (2026-12-22T07:08:04Z)

<!-- codex-review-receipt:v1 -->

Codex Review: Didn't find any major issues. Another round soon, please!

**Reviewed commit:** `add5ded510`

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** (2026-12-22T07:18:46Z)

<!-- grok-review:v1 {"sha":"add5ded510d5e860423ca4d1c3abe1e73f6e7e1b","verdict":"ok"} -->
Review Grok OK sur `add5ded`
Vérifié : bump mineur dans `uv.lock` (`transformers` 5.21.0 → 5.25.0 et dépendances transitives `huggingface-hub` / `hf-xet`), aucun changement cassant sur les API utilisées dans `finetune.py` (`AutoTokenizer`, `AutoModelForSequenceClassification`, `get_linear_schedule_with_warmup`).
— Grok Bot (Reviewer)
