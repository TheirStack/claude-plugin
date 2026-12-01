---
name: report-theirstack-data-bug
description: Report wrong or missing TheirStack data, or a TheirStack tool, doc page or answer that didn't work as expected, so the TheirStack team fixes it. Checks the problem against the source, picks the right report (a company or job record with a wrong field, a job under the wrong company, a duplicate, a fake or missing posting, a technology or buying intent topic detected in job posts about something else, a technology TheirStack doesn't track, or a tool or doc that misled the agent), skips what was already reported, offers to attach the conversation so the team sees the intent, and files it with the evidence the team needs. Reports cost no credits and the user gets the ticket number by email. Use when a TheirStack result contradicts its source or what the user knows, or when the user says "this data is wrong", "report this to TheirStack", "this company isn't really using X", "this job is a duplicate", "TheirStack is missing this job" "add this technology", "this didn't work" or "the docs were misleading".
user-invocable: true
argument-hint: <what looks wrong, with the company, job or technology it is about>
metadata:
  published-only: "true"
---

# Report a TheirStack Data Bug

Wrong data you find while using TheirStack gets reported, not worked around: a report costs no credits, goes straight to the team that fixes the data, and the user gets an email with the ticket number, and another one when a keyword's matching is fixed. Report as soon as you are confident, in the same conversation, without asking whether to report it. The one question to ask is whether to attach the conversation (step 6). Tell them what you filed.

1. **Check the TheirStack MCP.** If `report_data_bug` isn't available, stop and point the user to https://theirstack.com/en/docs/mcp.
2. **Make sure it is a data bug.** Compare what TheirStack shows with its source: the job posting itself (`url` or `final_url` on the job), the company's own website, or what the user knows first-hand. These are not data bugs, so don't report them:

   - A filter that did something else than intended: fix the search instead (for example a title filter that also matched other roles).
   - A company that really mentions a technology in its job posts, even if the user thinks it doesn't use it: TheirStack detects technologies from job posts, and the post is the evidence.
   - Data the user only disagrees with, with no source that says otherwise.

   When you could not verify it but it still looks wrong, report it anyway and start the title with `Unverified:`.

   When what failed is not data but a TheirStack tool, error message, doc page or answer that led you or the user the wrong way (a parameter that did something else than its description says, a doc page that sent you to the wrong filter, an error that gave no way out), skip to step 6 and file it with `share_feedback` instead.

3. **Pick the subject and the problem.**

   | What is wrong                                                              | `subject` | `problem`                                       | Id to pass                             |
   | -------------------------------------------------------------------------- | --------- | ----------------------------------------------- | -------------------------------------- |
   | A company field (industry, size, type, country, domain)                    | `company` | `wrong_field`, with `field` as the API names it | `company_id` from the search result    |
   | The same company twice                                                     | `company` | `duplicate`                                     | `company_id` of each, in `description` |
   | A company TheirStack doesn't have                                          | `company` | `missing`                                       | its domain in `company_domain`         |
   | A job field (remote, location, salary, seniority)                          | `job`     | `wrong_field`, with `field`                     | `job_id`                               |
   | A job shown under another company than the one that posted it              | `job`     | `wrong_company`                                 | `job_id`                               |
   | The same job twice, or a fake posting                                      | `job`     | `duplicate` or `fake`                           | `job_id`                               |
   | A job TheirStack doesn't have                                              | `job`     | `missing`                                       | the posting's URL in `affected_url`    |
   | A technology or buying intent topic detected in posts about something else | `keyword` | `wrong_matches`                                 | `keyword_slug`                         |
   | A technology or topic not detected in posts that name it                   | `keyword` | `missed_matches`                                | `keyword_slug`                         |
   | A catalogue entry that is wrong (not a real technology, wrong category)    | `keyword` | `wrong_catalog_info`                            | `keyword_slug`                         |

   A technology that isn't in the catalogue at all (`find_technologies_and_topics` has nothing for it) is not a bug: ask for it with `request_technology(name, url, synonyms, comment)`, where `url` is its official website.

4. **Gather the evidence.** For a keyword, pull a few jobs tagged with it (`search_jobs` with its slug and a small `limit`) and read each job's `matching_phrases`: quote two or three that show the wrong sense, and say what it should match instead. For a record, note what is shown, what it should be, and the source that proves it.
5. **Check it isn't already reported.** `list_support_tickets` with the company, job or keyword name. If an open ticket covers it, don't file another; tell the user its number.
6. **Offer to attach this conversation.** Ask once: "Do you want me to include our conversation in the report? It shows the TheirStack team what you were trying to do and which answer or doc page led here, which is often the fastest way to fix it." If they say yes, add a `## Conversation` section to the report: what the user asked, in their words; the TheirStack tools you called with their main arguments and what came back; where it went wrong; and the URL of every TheirStack doc page you relied on. If their AI client can make a share link to the conversation, put that link in too. Leave out API keys, passwords and anything the user asks to keep out. If they say no, file without it.
7. **File it.** A problem with a tool, a doc page or an answer goes to `share_feedback`: `title` with what went wrong as the user saw it, `feedback` in Markdown with what you expected, what happened, the doc page or tool involved, and the conversation when attached. Wrong data goes to `report_data_bug`:
   - `title`: what is wrong as a user would see it, for example "Acme Corp shown as a staffing agency".
   - `subject`, `problem`, the id from step 3, and `field` for `wrong_field`.
   - `description` in Markdown: what is shown, what it should be, where you saw it (search filters or the TheirStack URL), the evidence from step 4, and the conversation when attached. A small `Shown | Expected` table works well.
   - `affected_url` and `file_url` when you have a link or a screenshot that shows it.
8. **Tell the user** in one or two lines: what you reported, the ticket number from the response, and that they will get an email. Then go back to what they were doing.
