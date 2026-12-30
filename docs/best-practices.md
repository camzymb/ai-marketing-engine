# Marketing best practices

Good marketing practices to use with this project, written for small businesses and the people who help them. Use them to check what the agents suggest, or on their own without the code.

Last checked on 30 December 2026. Platforms change, so open the source before you quote a number.

## How sure are we?

| Label | What it means |
| --- | --- |
| **Strong** | The platform says so itself, or several studies agree |
| **One study** | One study found it, often by a company that sells a tool for it |
| **Theory** | It makes sense, and we haven't tested it |
| **Mixed** | Sources disagree |

## Ten rules to start with

1. Decide the one action you want from people before you design or post anything.
2. Answer the question first and explain after.
3. Keep important information as real text, not only in images, PDFs or slides.
4. Put proof next to the button, with a name and a result.
5. Be specific about who, where, how much and how long.
6. Tell true stories only this business can tell.
7. Improve pages that already get seen before you write new ones.
8. On social media, show the result before you explain how it was made.
9. Pick one main number per goal and write down where it started.
10. Nothing goes live without a person's yes, and no quote or number is ever made up.

## Website pages

| Part | What to write | Example (invented company) |
| --- | --- | --- |
| Page title | The offer, then the name. Different on every page | Office lunch catering in Zurich - Kanel Catering |
| Main heading (H1) | The offer in plain words | Office lunches in Zurich for teams of 10 to 100 |
| First two sentences | What it is, who it's for and what they get | We cook and deliver office lunches before 11:30 every weekday. |
| Main button | One action, in words that say what happens | Get a lunch quote |
| Proof | A real quote with a name, or client logos | Only words the client approved |
| Price | A starting price, or how the price is set | From CHF 18 per person |
| Alt text | A short description of what the picture shows | Six lunch boxes with salmon and rye bread on an office table |
| Link text | Where the link goes | See our lunch menu |

Check that nothing covers the main button on a phone, including the cookie box.

## SEO

| Do this | How sure |
| --- | --- |
| Give each page its own title and description. Google [may write its own title](https://developers.google.com/search/docs/appearance/title-link) from your heading | Strong |
| Write from first-hand experience, because Google asks for [original content](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) | Strong |
| Keep one address per page, and redirect old ones | Strong |
| Send the sitemap to Google and Bing, and check that new pages are in it | Strong |
| Fill in Google Business Profile if you meet customers in person | Strong |
| Improve pages at position 11 to 40 before writing new ones | Theory |

Google says a magic word count, the keywords meta tag and keywords in the domain name [don't matter much](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).

## AI search (AEO and GEO)

| Do this | How sure |
| --- | --- |
| Put the main text in the page's HTML. A 2024 [Vercel study](https://vercel.com/blog/the-rise-of-the-ai-crawler) found that the major AI crawlers don't run JavaScript | Strong |
| Give the short answer in the first 100 words. [Surfer](https://surfer.ai/blog/ai-citations-first-100-words/) found 38% of citations in Google's AI Overviews came from there | One study |
| Add real numbers, quotes and named sources, which helped most in a [university test](https://arxiv.org/pdf/2311.09735v2.pdf) | One study |
| Get mentioned on other websites, and never buy or fake it | One study |
| Say what you do and where, in the words customers use | Theory |

**Crawlers that decide if you show up in answers:** Googlebot, Bingbot, [OAI-SearchBot](https://developers.openai.com/api/docs/bots), [Claude-SearchBot and Claude-User](https://support.claude.com/en/articles/8896518) and [PerplexityBot](https://docs.perplexity.ai/docs/resources/perplexity-crawlers). GPTBot and ClaudeBot collect text for training, so blocking those is a separate choice.

**Monthly check**

1. Write ten questions a customer would ask, with the city and the problem in them.
2. Ask them in ChatGPT, Claude, Gemini and Perplexity, several times each.
3. Write down who is named and which pages are linked.
4. Improve the site and ask again a month later.

The AEO probe in this repo does the Claude part of this check for you.

## Measuring

| Goal | Main number |
| --- | --- |
| Sell online | Purchases or revenue |
| Get enquiries | Booked calls or forms sent |
| Be better known | People reached outside your network |
| Be found in AI | How often you're named in your ten questions |

- Conversion rate = purchases ÷ visits
- Revenue per visit = revenue ÷ visits
- Ask every new contact "How did you hear about us?", because analytics tools can't see everything.
- Analytics misses people who decline cookies, so compare it with Search Console and your CRM.

## LinkedIn and Instagram

| Do this | How sure |
| --- | --- |
| Tell a true story with a person, a place and what happened | Theory |
| Avoid "comment to agree" posts. LinkedIn is [showing fewer of them](https://news.linkedin.com/2026/ImprovingTheFeed) | Strong |
| Let a person post, and use the company page as support. About [75% of LinkedIn content cited by AI](https://www.meltwater.com/en/blog/linkedin-ai-visibility-study) comes from people | One study |
| Write the main point in the caption and not only on the slides | Theory |
| Articles or short posts for AI search? [Semrush](https://www.semrush.com/blog/linkedin-ai-visibility-study/) and [Meltwater](https://www.meltwater.com/en/blog/linkedin-ai-visibility-study) found opposite results, so test both | Mixed |
| On Instagram, aim for watch time, likes and sends | Strong |

## Email and CRM

- Get consent before sending marketing email, and save when and how each person signed up.
- Set up SPF, DKIM and DMARC, and keep spam reports [well under 0.3%](https://support.google.com/a/answer/81126).
- Give every lead a source, one owner and one next step with a date.
- Agree on how fast you reply, such as within one working day.

## Before a website goes live

This is general information and not legal advice.

**Legal**

- [ ] Every font has a licence that covers websites, and the files are on your own server
- [ ] Every photo has a saved link and licence
- [ ] Tracking waits until the visitor says yes
- [ ] The privacy policy matches the tools the site really uses
- [ ] Company name, address and email are on the site where the law asks for them
- [ ] No invented reviews, clients or numbers

**Security**

- [ ] No keys or passwords in the code or its history
- [ ] Every database table has access rules, tested while logged out
- [ ] Forms have spam protection and limits
- [ ] AI features have a monthly spending limit
- [ ] Packages are updated, and there is a backup you've tried to restore
- [ ] Two-step login is on for the domain, hosting, email and GitHub

For logins, payments or sensitive data, pay a specialist to test it.

## Claims to be careful with

| Claim | What we found |
| --- | --- |
| You need an llms.txt file | [Google Search doesn't use it](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide). Having one does no harm |
| Schema markup gets you into AI answers | Google says no special markup is needed. It still helps with rich results |
| Answers must be 40 to 60 words | A rule of thumb. We found no research behind it |

Found a mistake or a better source? Open an issue on GitHub.
