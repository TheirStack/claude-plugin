# TheirStack for Claude

TheirStack provides real-time job data and the signals it reveals: the technologies a company uses, the markets it enters, the teams it grows and the problems it's hiring to solve. We have collected 273M job posts from 373k sources and found 461M signals in them. Use the data to find buyers, enrich company records and build products, through APIs, AI agents, webhooks, datasets and a web app. Sales teams and agencies, intelligence platforms, job boards and investors use it for outbound, enrichment, market research and job board backfilling. This plugin connects Claude to your TheirStack account. Ask about hiring and tech stacks in plain language.

## What you can ask

- Find jobs by title, company, location, technology, salary, seniority or remote policy, posted in the last day or the last year.
- Find companies that use a technology (Snowflake, Salesforce, Kubernetes and around 33,000 others), filtered by country, industry, size or the roles they are hiring for.
- List the technologies a specific company uses, with a confidence level and the dates we first and last saw each one in their job posts.
- See what a company is investing in, from the topics that come up in its job descriptions.
- Open any search in the TheirStack app to refine it or export the results.
- Save a search, add companies to a list or set up a webhook for new matches, without leaving the chat.

Some examples:

- "Which companies in Germany use Snowflake and are hiring data engineers?"
- "What technologies does Stripe use?"
- "Show me remote senior Python jobs posted this week"

## Skills

The plugin comes with four research workflows:

- `find-theirstack-sales-signals`: give it your product's website and it finds the hiring and tech stack signals your sales team should prospect on.
- `find-lookalike-companies`: give it a few customers you have won and it finds companies that look like them now.
- `job-description-keyword-research`: give it your product's website and it finds the phrases companies use in job posts when they have the problem you solve.
- `research-company-brand-book`: give it your company's website and it fills your workspace brand book: products, problems, ideal customer profiles as company searches, customers and competitors. The other skills start from it.

Four for everyday searches:

- `search-jobs`: finds the job postings you describe, checks a sample is right before pulling the rest, and returns them with their links.
- `search-companies-by-hiring-activity`: finds companies by what and how much they are hiring, ranked by recent job posts, with a link to the posts behind each one.
- `search-companies-by-tech-stack`: finds companies that use the technologies you name, with how sure and how recent each detection is.
- `company-tech-stack-lookup`: lists the technologies one company uses, with the job posts that prove the ones you care about.

And one to keep the data right:

- `report-theirstack-data-bug`: when a result looks wrong (a company with the wrong industry, a job under the wrong company, a duplicate, a technology detected in job posts about something else), it checks the source and reports it to the TheirStack team with the evidence. It also reports a tool or doc page that didn't work as expected, and offers to attach the conversation so the team sees what you were trying to do. Reports cost no credits, and you get the ticket number by email.

## Setup

Install the plugin, then connect your TheirStack account when Claude asks. Sign-in uses OAuth, so you never paste an API key. You need a TheirStack account; you can [sign up for free](https://app.theirstack.com).

## What it connects to

- The TheirStack MCP server at `https://api.theirstack.com/mcp`, over HTTPS with OAuth. Your questions are turned into searches against your TheirStack workspace. Searches use the credits on your workspace (1 credit per job, 3 per company), the same as the TheirStack API. Looking up locations, industries and technology names is free.
- Websites you point it at: the skills read the product website you give them, using Claude's own web tools, to understand what you sell.

The plugin runs no local code, installs no packages and sends nothing anywhere else.

## Support and privacy

- Documentation: https://theirstack.com/en/docs/mcp
- Support: support@theirstack.com or https://theirstack.com/en/contact
- Privacy policy: https://theirstack.com/en/docs/legal/privacy-policy
- Terms: https://theirstack.com/en/docs/legal/terms-and-conditions
