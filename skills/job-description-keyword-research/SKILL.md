---
name: job-description-keyword-research
description: Do keyword research for job-description search on TheirStack. Works for any product or service offering, not just SaaS. Reads the offering's OWN website to understand what it sells and the problems it solves, derives the pains a buyer would describe in a job posting, expands each pain into a wide set of synonyms and real-world phrasings, then iterates against real job postings via the TheirStack MCP — reading actual descriptions to learn how companies phrase each problem, mining new phrasings, and refining the list round after round. Returns keyword groups, each explained and tied to a feature or service, with a live job count and a ready-made, pre-filtered TheirStack job-search URL. Use when the user says "keyword research for job postings", "what keywords should I search in job descriptions for <product>", "find the pain keywords for <product>", "build job-description search terms", or pastes a product or service URL for keyword research.
user-invocable: true
argument-hint: <product-url> [extra URLs or free-text context]
---

# Job Description Keyword Research

Given the website of any product or service offering, build the **keyword groups** its GTM team should search inside job descriptions to find companies that have the problem the offering solves. This works for any offering that sells one or more products or services — not just SaaS. It follows the [identify-companies guide](https://theirstack.com/en/docs/guides/how-to-identify-companies-with-problems-your-software-solves): read the offering → derive the pains a buyer would describe when hiring → expand each pain into many phrasings → **iterate against real job postings** on a short window until the list stops growing → choose how far back each group is worth counting → size each group once and hand back a deep-link.

The differentiator of this skill is the **iteration loop**: it does not guess keywords once. It reads real job descriptions on TheirStack, learns the exact words companies use for each pain, mines new synonyms from them, and refines round after round.

## Input

A **product or service URL** (the offering you want keywords for). May also include **extra URLs** (a feature page, a use-case page, a docs site) and/or **free-text context** (the seller's notes on ICP, the geography to focus on, the offering to push). Read every URL given and fold any free-text guidance into the research — it overrides your own inference where they disagree. If no URL is given at all, ask for one and stop.

**Run end-to-end — do NOT stop to confirm the research.** There is no human checkpoint: research the product, iterate against real jobs, and produce the full report in one pass.

## Pre-check — verify the TheirStack tools are available (run FIRST, before anything else)

This skill cannot run without the **TheirStack MCP** connected. Before reading any website or running any step:

1. Check whether the TheirStack tools are available in this session — look for `search_jobs` and the URL builder `generate_app_url` (some clients show them with a prefix, e.g. `theirstack__search_jobs`). This skill works on **whole-word job-description phrases**, not catalog slugs, so it needs no catalog tool.
2. **If they are present**, continue to the Steps.
3. **If they are missing**, STOP and point the user to the setup guide, then wait — do not attempt the rest of the skill:

   > The TheirStack MCP isn't connected, and this skill needs it to read real job postings and size each keyword group. Follow the setup guide to install it, then re-run: https://theirstack.com/en/docs/mcp

## Hard rules

- **Keywords are the BUYER's words, not the seller's.** A keyword group must match how a hiring company phrases its _problem_ in a job description, not how the vendor markets its solution. "expense report", "chase receipts", "month-end close" — not "spend management platform". Marketing nouns rarely appear in job posts; the manual tasks and pains do.
- **Research the offering from its WEBSITE only.** Read the offering's site with your web browsing or fetch tool. Do **not** call `search_jobs` to learn what the offering does — that feeds demand-side job-posting patterns back into keyword generation (circular results) and charges credits on a step that does not need them.
- **Iterate against real postings — never guess once.** Every group must be grounded by reading actual job descriptions on TheirStack (Step 3). Mine the real phrasings, add them, re-run. A group that was never checked against a real posting is not done.
- **Sizing and reading both cost credits.** A [count](https://theirstack.com/en/docs/api-reference/features/count-results) (`include_total_results: true` + `limit: 1`) costs **1 credit when anything matches and nothing when it doesn't**, whatever the total. Pulling real job descriptions to read them **costs 1 credit per job returned** — keep each sample small (5–10 jobs) and only pull what you need to mine phrasings. Tell the user roughly how many credits the run used.
- **A date filter is mandatory, and it is short while you iterate.** `search_jobs` requires at least one date filter. Every count and sample read in Step 3 uses `posted_at_max_age_days: 7`. The window of the final count is chosen per group in Step 4 (7, 30 or 90 days), unless the user asks for a specific window, which then applies to every group. Counts are a **flow within their window**, not a cumulative total — say so.
- **Never iterate on a long window.** A count reads every posting in its window, so a 90-day count costs more than ten times a 7-day one and returns the same phrasings to mine. The long window is for one final count per group, never for a round of Step 3.
- **One search at a time.** Wait for each count or sample read to return before sending the next. Never send them in parallel, and never run the groups in parallel subagents: searches sent together queue behind each other and time out.
- **Never repeat a search that failed.** After a timeout, do not send the same filters again: take the next shorter window (90 → 30 → 7 days) or tighten the group, and say in the report which count sits on a shorter window than the one chosen for it. After a gateway error (502, 504) or a call that returns nothing at all, wait a minute before any other search: the first one may still be running, and a second copy doubles the load.
- **A product name is not a pain.** A phrase that names a product or one of its modules ("Salesforce Data Cloud", "Experience Cloud") matches every posting that lists it in a stack, whether or not the company has the problem. Keep product names out of a pain group: they belong in a technology filter. A group whose count is carried by one product name is a technology count.
- **Check an exclusion before you keep it.** Count the group once without `job_description_contains_not` and once with it. If the count falls by far more than the false positives you saw in the sample, drop the exclusion and remove the noisy positive phrase instead. Remove a phrase that brings false positives before you reach for an exclusion.
- **Ground or drop.** A keyword group that returns ~0 jobs, or whose sampled jobs are mostly irrelevant, is not actionable — tighten it, or drop it and note why.

## Step 1 — Research the product → product↔pain map

1. **Read MULTIPLE pages of the product site, not only the landing.** Read the home, **product / features**, **solutions / use-cases**, **pricing**, **integrations**, and **customers / case studies**. If you can only fetch the landing, follow the obvious nav links and read at least 3–5 pages. Fold in any extra URLs and free-text context passed in.

2. **Build the product↔pain map.** For each distinct feature / use-case the product sells, capture:

   - **Feature** — the offering, in the company's own framing (e.g. "Expense management").
   - **What it does** — a one-line description of the feature (this is the product-description column the report keeps).
   - **Pains / jobs-to-be-done** — the concrete manual tasks, broken processes or responsibilities a company would mention in a job post when it has this problem (e.g. "manually chasing receipts", "reconciling card expenses", "month-end close").
   - **Owner roles** — the job titles of the people who own that pain (e.g. Bookkeeper, Accounting Manager) — used to optionally narrow a group by `job_title_or` when a pain phrase is too generic on its own.

   Example row for an expense-management product:

   - **Feature** — Expense management.
   - **What it does** — Lets employees submit expenses and finance reconcile and reimburse them.
   - **Pains / jobs-to-be-done** — "manually chasing receipts", "reconciling corporate card spend", "processing employee reimbursements", "month-end close".
   - **Owner roles** — Bookkeeper, Accounts Payable Clerk, Accounting Manager.

   This map is the seed for the keyword groups. One feature can spawn several groups; one group maps back to exactly one feature.

## Step 2 — Expand each pain into a keyword group (lots of synonyms)

3. **For each pain, brainstorm a WIDE set of phrasings** — the words a hiring manager would actually write. Go broad on purpose: verb and noun forms ("reconcile" / "reconciliation"), tool-agnostic descriptions of the manual process, common abbreviations, regional spellings, and **the same pain in every language spoken in the countries the user is targeting jobs in** (one language pass per target country — pain phrasing and role titles don't translate 1:1, so do a real per-language pass, not a literal translation). If the user targets jobs in Germany, France and Spain, cover German, French and Spanish; if only the US, English is enough. This first list is a hypothesis; Step 3 corrects it.

4. **Turn each group into a search filter.** Pass each group as literal words or phrases in `job_description_contains_or`. A job matches any entry; words within a multiword entry must be adjacent and in order. Example: `["expense report", "chase receipts", "chase invoices", "reimbursement"]`.
   - List spelling variants, abbreviations and verb forms as separate entries. Matching uses whole words; an entry like `expense` does not match `inexpensive`. Normalized phrase search folds case and accents and treats punctuation as word boundaries, so validate the actual returned descriptions.
   - To cut false positives, use `job_description_contains_not` with literal words or phrases found in Step 3. Any matching exclusion removes the job.
   - Combine description phrases with `job_title_or`, technology, geography or company filters for context. There is no `job_description_contains_and`; one OR list cannot require two separate concepts. Use a more specific adjacent phrase or split the searches and compare the results.
   - Use the contains filters for new searches. Description regex filters are deprecated and retained for existing searches. Do not put regex flags, boundaries, alternations or proximity expressions in a contains entry; they do not express those rules.

## Step 3 — Ground & iterate against real job postings (the core loop)

Repeat this loop per keyword group until it **saturates** (a round adds no genuinely new phrasing) or you hit ~3–4 rounds:

5. **Size it on the iteration window (1 credit).** Call `search_jobs` as a count — `include_total_results: true`, `limit: 1`, `posted_at_max_age_days: 7`, plus the group's `job_description_contains_or` and any `job_description_contains_not`. Read `metadata.total_results` (jobs) and `metadata.total_companies`.

   - **Fewer than 5 jobs:** there is too little to read. Re-run the count with `posted_at_max_age_days: 30` and keep that group on 30 days for the rest of this step.
   - **Still fewer than 5 at 30 days:** the group is too rare to iterate on. Read what there is once, then tighten it, merge it into a neighbouring group or drop it (Hard rules, "Ground or drop"). Do not widen to 90 days to look for more.

6. **Read real postings (costs credits).** Pull a small sample — `limit: 5`–`10` — for the same filter and the same window as the count, and read each `description`. This is the heart of the skill: see how companies actually phrase the pain.

   - **Mine new phrasings** the postings use that aren't in your group yet → add them.
   - **Spot false positives** — jobs that matched but don't really signal the pain → first remove or narrow the positive phrase that brought them; add a specific literal phrase to `job_description_contains_not` only when no positive phrase can be changed, and check it as the Hard rules say.
   - **Pull sample jobs from different sources/geographies** (don't over-fit to one job board or one country) so the phrasings generalize.

7. **Re-run** the count with the refined group, on the same window, and note the delta. Stop when new rounds stop adding real phrasings.

8. **Cross-check overlap.** When two groups are near-duplicates, merge them; when one group secretly bundles two distinct pains, split it. The goal is a small set of clean, well-separated groups, each tied to one feature.

## Step 4 — Choose each group's window, then size and deep-link it

9. **Choose the final window for each group: 7, 30 or 90 days.** A user-stated window wins for every group; skip the rest of this step's choice. Otherwise answer one question per group, for this offering: **how long after the posting is this company still worth contacting?**

   - **7 days — the opportunity closes when the role is filled.** The offering supplies or competes for the hire itself: staffing and recruiting agencies, people or IT consultancies placing consultants, RPO, interim and contractor placement, job boards. A role posted two months ago is filled or already has a supplier, so older postings are dead leads.
   - **30 days — the opportunity is tied to the hire arriving.** The posting marks something bought around the new person or the new team in the following weeks: relocation, onboarding, equipment, background checks, training for the role.
   - **90 days — the need outlasts the hire.** The posting describes a lasting condition of the company: a manual process, a migration, a tool or compliance gap, a team being built. The company has the problem whether or not the role is filled, so a posting from last quarter is still a valid reason to reach out.

   Decide per group, not once for the offering: a consultancy can have one group that is a role to fill this week (7 days) and another that reveals a transformation programme (90 days). When two windows both look right, take the shorter one: the list is fresher, and the reader can widen it from the link.

10. **Final count, once per group.** If Step 3 already counted the converged filter on the chosen window, that count is the final one: do not query again. Otherwise make one count (1 credit) with the converged filter and the chosen `posted_at_max_age_days`. One group at a time.

11. **One deep-link per group** so the count opens the live, pre-filtered search — **do NOT create saved searches.** Call `generate_app_url` with `type: "job_search"` and `filters` set to the same filters you sized with, including the group's own `posted_at_max_age_days`, **minus the count-only flags** (`include_total_results`, `limit`). It returns a URL that opens the jobs search and runs it for whoever opens it. Put that URL on the count.

## Output

Write the output **in the user's language** (match the conversation). Professional tone, no emojis. Build a self-contained report in this order:

**Product summary** — a short heading with the product name, then a one-line **What they sell** and a one-line **Value proposition**, in the company's own framing.

**Keyword groups** — a table giving the at-a-glance map, with these columns:

| Feature | What it does | Keyword group | What the keywords signal | Window | Jobs | Open in TheirStack |
| ------- | ------------ | ------------- | ------------------------ | ------ | ---- | ------------------ |

- **Feature** and **What it does** come straight from the Step 1 product↔pain map (this is the product-description info the user asked to keep in the table).
- **Window** is the group's final window from Step 4 (`7 days`, `30 days` or `90 days`).
- **Jobs** is the live count from Step 4 within that window; it is the hyperlink target if you prefer linking the number, otherwise put the deep-link in **Open in TheirStack**. Groups on different windows are not comparable by this number: do not rank or total them across windows.

Then, **one short subsection per keyword group** (ordered by relevance to the product, most on-the-nose pain first), each containing:

- A one-line **explanation** of the buying signal — what hiring need the group detects and why it maps to this feature.
- The **final keyword list** (the converged literal words and phrases, kept copy-pasteable).
- The **job count** and the **company count** over the group's window, with the count linked to the deep-link job-search URL.
- The **window and why**, in one line: how fresh a posting has to be for this offering (e.g. "7 days: the agency competes for the role itself, so a posting older than a week is usually taken" or "90 days: the manual close process is still there after the hire").
- One line of **iteration notes** when relevant — phrasings added from real postings, false positives excluded, or roles used to narrow (e.g. "added 'three-way match' and 'AP aging' from sampled postings; excluded 'expense' on its own — too noisy").

End with: a one-line note that each link opens the live, pre-filtered search in the app (nothing is saved to the account), the **posting window** each count covers (it differs per group; a count is a flow within its own window, so counts on different windows do not compare), a rough **credit cost** of the run (sizing and sample reads both count), and any group dropped for lack of real matches. If the user wants any group monitored over time, offer to turn it into a saved search with email alerts — but only on request.

## Notes

- **Buyer's words win.** The single most common failure is filling a group with the vendor's marketing vocabulary. Always reset to: _what would a hiring manager type into a job description when they have this pain?_
- **Iterate, don't guess.** The value of this skill over a one-shot prompt is Step 3 — reading real postings and refining. Don't skip it to save credits; just keep samples small.
- **Counts vs reads.** A count (`include_total_results`, `limit: 1`) costs 1 credit per group that has matches; reading real descriptions costs 1 credit per job returned. Never pull large batches just to size.
- **Combine for precision.** A generic pain phrase (e.g. "reporting") gets sharper when ANDed with a role (`job_title_or`) or a technology filter. Use an adjacent phrase when the description itself must express the relationship; unrelated entries in `job_description_contains_or` are alternatives, not an AND.
- **Re-run per market.** Pain phrasing and role titles don't translate 1:1 — do a real per-language pass for every language spoken in the countries the user is targeting jobs in (as many languages as target countries), not a literal translation.
