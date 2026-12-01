---
name: search-companies-by-tech-stack
description: >-
  Find companies on TheirStack that use one or more technologies (technographic prospecting), narrowed by country, industry, size, revenue or funding, and return them with how sure the detection is, when each technology was first and last seen, and the job posts behind it. Resolves every technology to its catalogue slug before searching, handles "any of", "all of" and "uses X but not Y", keeps current users apart from historical ones, counts before paying, and reports the credits spent. Use when the user says "companies using <technology>", "who uses <tool> in <country>", "find <competitor> customers", "companies with <tech A> and <tech B>", "users of <tool> that don't use <tool>", "recent adopters of <technology>", "technographic list", or "build a TAM by tech stack". For one company's full stack use company-tech-stack-lookup; for companies hiring for a technology right now use search-companies-by-hiring-activity.
user-invocable: true
argument-hint: <technologies and the companies you want, e.g. "Snowflake users in Germany with 200 to 2,000 employees">
---

# Search Companies by Tech Stack

TheirStack detects a technology when a company names it in its job posts. A company found costs 3 credits, and the technologies it matched come with it. Go little by little: resolve, count, show the user 4 or 5 example companies, refine the search with them, and pull more only once they say it is the list they want. Never pull everything in the first call.

1. **Check the TheirStack MCP.** If `search_companies` isn't available, stop and point the user to https://theirstack.com/en/docs/mcp.
2. **Resolve every technology first.** Look each one up with `find_technologies_and_topics` (`q` set to its name, `keyword_type: "technology"`, free) and pick the entry whose name, category and description fit. Results come sorted by how many companies use each, which helps tell a product from a namesake. When two entries are plausible, ask. Never pass a slug you guessed. A whole category ("any CRM") goes in `tech_filters.keyword_category_slug_or`, with slugs from `list_keyword_categories`. A technology the catalogue lacks is not searchable as a technology, so tell the user and offer `request_technology` (`name`, `url` as its official website).
3. **Write the logic.**

   | The user wants                          | Filter                                                                |
   | --------------------------------------- | --------------------------------------------------------------------- |
   | Any of these technologies               | `company_technology_slug_or`                                          |
   | All of these technologies               | `company_technology_slug_and`                                         |
   | Uses X but not Y (displacement)         | X in `company_technology_slug_or`, Y in `company_technology_slug_not` |
   | A technology plus a buying intent topic | both in `company_technology_slug_and` and `company_keyword_slug_and`  |

   Technology and topic slugs in the `_or` filters add up (either one matches), they don't intersect. `company_technology_slug_not` removes only the companies where TheirStack saw Y, so a "not Y" list still contains Y users that never named it in a job post. Say so.

4. **Set how sure and how recent.** These go in `tech_filters` and apply to the technologies above.
   - `confidence_or`. Confidence grows with the number of mentions, their share within the category, their place (title and job URL weigh more) and their recency. For outbound use `["medium", "high"]`; keep `low` too when targeting small companies, which post few jobs.
   - `last_date_found_gte` keeps companies still naming the technology. Default to 12 months back for "uses".
   - `first_date_found_gte` finds companies that named it for the first time recently. That is the first job post mentioning it, not an adoption date, so call them "new mentions", not "new customers".
   - `min_jobs` sets how many of its jobs must mention it, and `max_rank: 1` keeps companies where it is the most mentioned in its category (their main tool, not a side one).
5. **Add only the firmographics the user needs.** `company_country_code_or` (HQ country, ISO-2), `industry_id_or` (ids from `list_industries`), `min_employee_count`, `max_employee_count`, `min_revenue_usd`, `funding_stage_or`. Each keeps only companies that have that field filled. To target where they hire instead of their HQ, use `job_filters` with `job_country_code_or` and a `posted_at_max_age_days`. Add `company_type: "direct_employer"`, because a recruiting agency's posts describe its clients' stacks.
6. **Count first.** `include_total_results: true` and `limit: 1` costs 3 credits when a company matches and nothing otherwise. Count the technology alone, then with the filters, so the user sees what each filter removes. A zero after a guessed slug means a bad slug, not an empty market.
7. **Show 4 or 5 examples, check them against the job posts and iterate with the user.** Pull them with `limit: 5` and read `technologies_found` for each: `confidence`, `jobs`, `first_date_found`, `last_date_found`. For two or three of them, and always when the name is short or common (Go, R, Spark, Make, Box), run `search_jobs` with `company_domain_or` set to the company, `job_technology_slug_or` set to the slug, `posted_at_max_age_days: 365` and `limit: 2` (1 credit per job), and read `matching_phrases`. A mention is not use when the post says nice to have, migrating away from, integrating with, or comes from a consultancy, reseller or vendor of that technology. If the matches are about something else, report it with the report-theirstack-data-bug skill and leave the technology out. Show the examples (company, industry, size, country, each technology's confidence and last seen date) and ask whether these are the companies they want. Then suggest 2 or 3 concrete refinements from what the examples show, for example: limit to an industry or a size range, an HQ country, only high confidence, seen in the last 6 months, leave out a competitor's users. Apply what they choose, count again and show 4 or 5 new examples. Repeat until they say the examples are right.
8. **Pull the rest in steps, only once the user is happy.** At 3 credits per company, tell them the count and the cost, and ask how many they want: the next page, the top N, or all. When it passes 100 credits or the budget they gave, check `get_credit_balance` (free) first. Pull a page at a time and stop to check in when the results drift. A page holds up to 500 companies on paid plans and 25 on the free plan. To see other technologies on the same companies, such as a competitor or an integration, add them to `expand_technology_slugs` in the same search rather than looking each company up.
9. **Read recency before you write.** For each technology on each company, from `last_date_found`:

   | Last seen in a job post | Write it as                                         |
   | ----------------------- | --------------------------------------------------- |
   | Last 90 days            | "uses X"                                            |
   | 3 to 12 months ago      | "used X as of <month>"                              |
   | Over 12 months ago      | history; don't lead with it, check it is still true |

   Rank by confidence, then by most recent `last_date_found`, then by `jobs`. A company that is not on the list may still use the technology without naming it in a job post; never report it as a non-user.

10. **Hand it back.** A table with company, domain, country, size, each technology's confidence, jobs and last seen date, and one evidence link where you checked it, then the total count, the filters in plain words and the credits spent. Link the search in the app with `generate_app_url` (`type: "company_search"`, `filters`). Offer to save the companies with `create_company_list` (`name`) and `add_companies_to_list` (`list_id`, `company_ids` from each company's `id`), and to save the search with `create_saved_search` (`type: "companies"`, `body` with the filters, `is_alert_active: true` to hear about new companies).
