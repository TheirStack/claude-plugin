---
name: company-tech-stack-lookup
description: >-
  Look up the technologies one company uses on TheirStack, from its name, domain or LinkedIn URL, and optionally the buying intent topics in its job posts. Returns each technology grouped by category with how sure the detection is, how many of its job posts mention it, when it was first and last seen, and links to the job posts that prove the ones that matter. Identifies the company by domain before paying, pulls the whole stack in one lookup, tells current use from history and a mention from real use, and never reports a technology as absent just because it was not detected. Use when the user says "what tech does <company> use", "<company> tech stack", "does <company> use <tool>", "which CRM does <company> use", "technographics for <domain>", "what is <company> working on", or is researching an account before outreach. For lists of companies that use a technology use search-companies-by-tech-stack.
user-invocable: true
argument-hint: <company domain, name or LinkedIn URL> [technologies or categories you care about]
---

# Company Tech Stack Lookup

TheirStack infers a company's stack from its job posts. A technographics lookup costs 3 credits per company however many technologies it returns, and nothing when the company isn't found. A buying intents lookup costs another 3.

1. **Check the TheirStack MCP.** If `get_company_technographics` isn't available, stop and point the user to https://theirstack.com/en/docs/mcp.
2. **Identify the company by domain.** Pass `company_domain` (a full URL or an email works too) or `company_linkedin_url`. `company_name` matches the exact name, case included, so with only a name find the company's official website first (ask the user, or read it from its own site). When a name could be several companies, or a group runs brands on different domains, ask which one. A subsidiary that hires under its own domain is usually a separate company in TheirStack, so look it up on its own and say which one you looked up.
3. **Pull the whole stack in one call.** Each call is billed as a lookup, so ask for everything at once with a high `limit` (for example 500) rather than paging. Narrow it only when the user asks about specific things, with `keyword_slug_or` (slugs from `find_technologies_and_topics`, free), `keyword_category_slug_or` (slugs from `list_keyword_categories`), `confidence_or` or `last_date_found_gte`. An empty answer to a narrowed question does not mean the company doesn't use it (step 6).
4. **Read each technology.**
   - `confidence` (`high`, `medium`, `low`) grows with the number of mentions, their share within the category, where they appear (title and job URL weigh more) and how recent they are. Low still comes from real mentions and is normal for companies that post few jobs.
   - `rank_within_category: 1` and a high `relative_occurrence_within_category` mark the company's main tool in that category; a CRM named in 40 posts beats one named in 4.
   - `jobs` and `jobs_last_30_days` show how much and how lately it is named.
   - `first_date_found` is the first job post that named it, not an adoption date, and never a renewal date.
5. **Write recency into every claim.** From `last_date_found`:

   | Last seen in a job post | Write it as                                         |
   | ----------------------- | --------------------------------------------------- |
   | Last 90 days            | "uses X"                                            |
   | 3 to 12 months ago      | "used X as of <month>"                              |
   | Over 12 months ago      | history; don't lead with it, check it is still true |

6. **Missing is not zero.** A technology that isn't listed may still be in use, because the company never named it in a job post, posts few jobs, or doesn't hire for that area. Say "not seen in its job posts", never "doesn't use". If the user asks about a specific tool that isn't listed, check its posts once with `search_jobs` (`company_domain_or`, `job_description_contains_or` with the tool's name, `posted_at_max_age_days: 365`, `limit: 3`, 1 credit per job). If the tool isn't in the catalogue at all, offer `request_technology` (`name`, `url` as its official website).
7. **Prove what you will rely on.** For the 3 to 5 technologies the user cares about, and always for short or common names (Go, R, Spark, Make, Box), run `search_jobs` with `company_domain_or` set to the company, `job_technology_slug_or` set to the slug, `posted_at_max_age_days: 365` and `limit: 2`, and read `matching_phrases` and the job link (`final_url` when present, else `url`). Mark each one as used (the role works with it), or as only mentioned (nice to have, migrating away from it, integrating with it, or a consultancy, reseller or recruiting agency naming a client's tool). If TheirStack matched text about something else, report it with the report-theirstack-data-bug skill.
8. **Add buying intents only when they help.** When the user wants to know what the company is working on or struggling with, call `get_company_buying_intents` with the same identifier (3 credits) and read it the same way (`confidence`, `jobs`, `first_date_found`, `last_date_found`). Keep the two apart in the answer. "Uses X" comes from technographics, "is hiring around Y" from intents.
9. **Keep evidence out of outreach copy.** If the user asks for a message, write what the stack suggests about their priorities, never "I saw in your job post" or a quote from one. The evidence stays in the research.
10. **Hand it back.** The stack grouped by category, main tool first, each with confidence, jobs, first and last seen and its recency wording; the technologies you proved, with their job links and used or mentioned; what was asked about and not seen; and the credits spent (lookups plus jobs). Link the company's job posts for those technologies in the app with `generate_app_url` (`type: "job_search"`, `filters` with `company_domain_or`, `job_technology_slug_or` and `posted_at_max_age_days`). Offer to watch the account with `create_saved_search` (`type: "jobs"`, the same filters in `body`, `is_alert_active: true`) so the user hears when it posts new jobs naming those technologies, and offer the search-companies-by-tech-stack skill to find companies with a similar stack.
