# Plan: a working retrieval baseline, better retrieval, a bigger corpus, and evaluation in CI

Status: draft for approval. Nothing here is built yet. Written so that another agent can implement it without this conversation.

Order matters: **A** (a trustworthy baseline) first, then **B** (a larger corpus and question set, so numbers mean something), then
**C** (improve retrieval and measure against the baseline), then **D** (quality gates in CI). Each step is its own PR.

Project rules that apply to every step: everything runs in Docker; DDD and TDD (write the failing test first); exact pinned
packages at least 2 weeks old; commit and PR messages must not mention AI tools; never read `.env` files; API keys come from User
Secrets and are passed to containers by name only; delete only after the user confirms the exact list; ask before merging.

## A. Fix the evaluation so it runs end to end (small)

Problem: `retrieval-eval --compare` fails with `POST /api/v1/search returned 429`. The API allows 60 searches per minute per key
(`RateLimiting:SearchPermitsPerMinute`) and `--compare` sends 45 questions x 3 modes = 135 searches for one tenant key.

Do:
1. `evals/freightrag_eval/client.py`: on `429`, wait for the `Retry-After` header (cap 65 s, at most 5 tries) and retry the same
   request; any other status stays an error. Tests with `httpx.MockTransport` first: retries then succeeds; gives up after the cap;
   does not retry 401/404/500; never logs the key or the query.
2. Pace requests (about 1 per second) so the retry path is the exception, not the rule. Test with an injected clock/sleep.
3. Do not raise the server limit: the limit is a security control, and the evaluation must live within it.
4. Re-run `docker compose --profile eval run --rm retrieval-eval --compare` (pass `API_HOST_PORT` on every compose command if 8080 is
   taken) and record the baseline in `docs/articles/hybrid-search.md` with the date and the corpus size.

Done when: the compare run completes, the baseline table is committed, `evals` unit tests pass in CI.

## B. A bigger corpus and question set (medium)

Why: with 26 documents, recall near 1.0 says little, and a difference of one chunk moves MRR visibly.

Do:
1. Extend the generators (`extract/tools/make_samples.py`, `make_realistic_samples.py` and the text generator that produced `data/`)
   to create about 200 documents across the two tenants: more loads, three document types, varied wording (abbreviations, line
   order, units), some hard cases (two loads with similar numbers, a detention rate that differs per load, a corrected invoice).
   Generated data only: no real company data. Commit the generator and a fixed seed, and the generated `data/` files if small.
2. Grow `evals/retrieval_set.jsonl` from 45 to at least 120 questions, generated from the same ground truth as the documents (so the
   expected chunk is known by construction) plus about 20% unanswerable questions. Keep the existing 45 unchanged so the baseline
   stays comparable, and report them separately.
3. Check that tenant isolation is still asserted on every result.
4. Ingest with `docker compose run --rm ingest`; measure and record the new baseline next to the old one.

Done when: the corpus and question set are reproducible from a seed, the baseline is recorded for both sets, and the README/docs
describe how to regenerate them.

## C. Improve retrieval and measure it (medium)

Candidates, in order; adopt one only if it beats the baseline on **both** question sets (the same discipline as the retry
experiment, which was rejected on evidence):
1. **Query-aware filters**: if the question contains a load, BOL or invoice identifier, restrict or boost chunks whose header has it
   (the chunk header already carries `Load:`/`Invoice:`). Pure domain logic, easy to test, no new dependency. Expect this to fix the
   near-ties such as "detention rate for load 48213".
2. **Reranking**: a small cross-encoder reranker (own container, internal network, pinned model) over the top 20. New dependency and
   latency: adopt only if the gain on MRR is clear (state the threshold before measuring, for example +0.03 MRR with no recall loss).
3. Tune `CandidateCount` and `RrfK` with the larger set (cheap, config only).

For each: write the experiment criteria first (what counts as a win), run `--compare`, record in a new article under
`docs/articles/`, and keep or revert on the numbers.

Done when: the chosen change (or "none helped") is documented with before/after tables.

## D. Quality gates in CI (medium)

1. A CI job `retrieval-gate`: build a model-free fixture (hand-made vectors, like the integration tests) so no Ollama is needed, load a
   small fixed corpus into the throwaway pgvector service, and compute recall@k and MRR with the existing metrics code.
2. Fail the job when recall@5 or MRR drops below thresholds stored in `evals/thresholds.json` (set a little below the measured
   baseline; changing a threshold needs a reviewed change and an explanation in the PR).
3. Add the answer-evaluation parts that need no model: fact-check and abstention logic on a saved answers file in `evals/fixtures/`,
   gate on `false answers == 0`.
4. Document the gate in the README and in `docs/articles/answer-evaluation.md`; leave the model-based faithfulness judge as a manual,
   local step (too slow and non-deterministic for CI).

Done when: a deliberately broken ranking change fails the gate in a test PR, and the normal PRs pass.

## Risks and notes
- The live corpus and the CI fixture are different on purpose; the gate catches code regressions, the local run measures real quality.
- A bigger corpus raises embedding time with a CPU Ollama; ingest is idempotent and skips duplicates before embedding.
- Do not tune on the question set you report; keep the original 45 as an untouched check.
- Daily spend cap: do not start long runs or subagents near the cap; implement on Sonnet.
