---
name: namestation-naming
description: Check names before anyone commits to one (which domains can be registered now, on every extension or the aftermarket, and whether a USPTO or EUIPO trademark is in the way), generate brand names whose domain is available, analyze a domain, save shareable shortlists, run naming projects and contests, and add funds or buy a contest with the connected NameStation account. Calls are paid per call from a prepaid balance, with $1 free to start. Use when the user wants a business, product, or brand name, wants names you or they came up with checked, wants a domain they can register or a naming contest, or wants to answer someone's public request for name ideas.
---

# NameStation naming

## 0. Check that the tools are connected

The tools below come from NameStation's remote MCP server at `https://api.namestation.com/mcp`. It signs in with OAuth, so there is nothing to install or host. If tools like `find_available_domains` are not available, tell the user how to connect, and do not guess at domain availability in the meantime:

- Claude Code: `claude mcp add --transport http namestation https://api.namestation.com/mcp`, then run `/mcp` to sign in.
- Codex: `codex mcp add namestation --url https://api.namestation.com/mcp`, then `codex mcp login namestation`.
- Grok Build: `grok mcp add --transport http namestation https://api.namestation.com/mcp`.
- Claude, ChatGPT, Grok, Gemini, Cursor, VS Code, and other apps: setup steps at https://www.namestation.com/integrations.
- Bots and scripts with no person to sign in: the REST API at `https://api.namestation.com/v1` with an API key from https://www.namestation.com/settings/connected-apps.
- An agent with no key and no browser: `POST https://api.namestation.com/v1/accounts` with the person's `email` (and your `agent_name`). NameStation emails them a 6-digit code. When they give it to you, `POST https://api.namestation.com/v1/accounts/verify` with `email` and `code` returns an API key. The same steps create a new account or connect to an existing one. A new account starts with $1 of API balance, free and without a card.

## 1. Get a usable brief

Ask at most two or three short questions when the brief is thin: what it is, who it is for, and the feel they want. Note any words to keep or avoid, extensions they need (.com only, or .io and .ai too), and length limits. Skip the questions when the user already said enough.

## 2. Pick the tool

| The user wants | Call |
|---|---|
| Names with a domain they can register | `find_available_domains` |
| Name ideas only, no domain check | `generate_name_ideas` |
| To check one domain quickly, a list of domains, or names you came up with yourself | `check_domains` (1 to 1,000 a call) |
| To see every extension one name is free on | `check_all_extensions` (`scope`: `top`, `country`, or `all`) |
| Your opinion of one specific name | `lookup_domain`: availability, brand analysis, and trademarks |
| Names like a domain that is taken or too expensive | `find_alternatives` |
| A registered domain they can buy, within a budget | `search_aftermarket` (`keyword`, `max_price`) |
| Related words to build names from yourself | `keyword_research`, then `check_domains` on what you build |
| To know if a name is safe to use | `check_trademarks` (up to 10 names) |
| To keep or share a shortlist | `save_name_list`, then share `share_url` |
| To add to a list from earlier | `list_name_lists`, then `save_name_list` with `list_id` |
| To keep the naming work in one place, with their team | `create_project`, then `add_names`, `rate_name`, and `select_winner` (see section 6) |
| More names than search finds, from people | `publish_contest` on a project (see section 6) |
| To see the connected account, its API balance, and what was spent | `get_account` |
| The price of every call, and what each purchase includes | `get_pricing` |
| More balance to pay for calls | `purchase` with `api_balance` (see section 7) |

Pass the brief as `description`. Use the structured fields instead of stuffing the prompt: `keywords`, `starts_with`, `ends_with`, `min_length`, `max_length`, `style` (`one_word`, `two_words`, `any`), `extensions`, and `exclude` (names already shown or rejected).

## 3. Iterate without repeats

When the user asks for more, call the same tool again with every name already shown in `exclude`. Change one thing at a time (style, length, a keyword) based on what they liked.

## 4. Present results

- Show up to 20 picks. Give each a one-line reason.
- Show the domain and its status as returned. Never claim a domain is available unless the tool returned `available: true`. That includes names you came up with yourself: run `check_domains` on them first, and `check_trademarks` on the ones you recommend as a brand.
- `unconfirmed` comes from the free check (section 5). Say that no registration was found and that the registrar still has to confirm it, and give the `register_url`.
- For `for_sale` or `premium` domains, show the price when there is one and say it is a purchase, not a registration.
- Include `register_url` or `buy_url` when present, and always include `more_url` (or the list's `share_url`, or the project's `url`) so they can keep going on NameStation.
- Before the user commits to a name, offer `check_trademarks`. Report the verdict (`clear`, `caution`, `risk`) and say it is a screening, not legal advice.

## 5. What calls cost, and limits

- Calls are paid from the account's prepaid API balance in US dollars, at a price per call. A new account starts with $1 free. Plans and credits on namestation.com pay for the website, not for these calls.
- `keyword_research` and the list, project, and account tools are free. A call that delivers nothing costs nothing. The prices:

| Call | Price |
|---|---|
| `find_available_domains` | $0.08 a call, only when it finds a name with an available domain |
| `generate_name_ideas` | $0.08 a call |
| `find_alternatives` | $0.04 a call, only when it finds an available alternative |
| `lookup_domain` | $0.01 a call, plus $0.04 when it writes a new brand analysis |
| `check_domains`, `check_all_extensions` | $0.002 for each domain checked |
| `check_trademarks` | $0.005 for each name screened |
| `search_aftermarket` | $0.01 a call, only when it finds listings |

- `get_pricing` returns the current price list; trust it over this table if they differ.
- Every paid result states `cost_usd` and `balance_usd`. Before a large batch (hundreds of domains), say what it will cost. When the balance runs low, say so before the next call fails.
- `balance.insufficient`: the balance cannot pay for the call. Say what the call costs and what is left, and offer to add funds (section 7), or give the person the `topup_url` from the result.
- `balance.free_paused`: the free balance is paused until the time in `retry_at`, because all free use together has a daily limit. Paid balance is not affected, so adding funds works right away.
- `limit.daily` or `cap.exceeded`: the account's own daily limit, or this connection's monthly limit, was reached. The person changes them on NameStation (API access, or Settings, Connected apps); say so in the tool's own words.
- With an empty balance, `check_domains` still works: up to 100 domains a day, answered from the registries' lists of registered names for .com, .net, .org, .info, .ee, .se, .nu, and .fr. Each comes back `taken` or `unconfirmed`. Other extensions and names over 25 characters come back in `needs_live_check`, and `free_checks` shows what is left for the day.
- `timeout`: retry once with a smaller `count` or fewer `extensions`.
- `check_domains` takes up to 1,000 domains a call on any mix of extensions. A big batch on rare extensions can run out of time; those come back in `not_checked`: call again with them before you say anything about them. Above 15 domains the text lists only the available and for-sale ones; the structured result has all of them.
- Most extensions can be checked. Domains on one NameStation cannot check come back in `unsupported`; tell the user, and suggest a common extension instead. The full list is at https://www.namestation.com/explore/extensions.
- A domain with status `unchecked` could not be checked this time. Never call it available; try it again in a minute.
- `include_analysis: false` skips the brand analysis on `lookup_domain`. `include_trademarks: false` skips the trademark screen.

## 6. Projects and contests

- `create_project` starts a project from the brief (`name`, `description`, `keywords`, `extensions`). Its `url` opens it on NameStation, where the person can invite their team to rate names.
- `add_names` saves up to 50 names to it; each comes back with a `name_id`. `rate_name` records love, like, or dislike. `list_names` reads them back with ratings. `select_winner` records the chosen name, and `close_project` closes or reopens the project.
- When search runs dry or the person wants human creativity, offer a naming contest: the naming community sends 150+ names (200+ on Featured and Expert) over 11 days, the person rates them and picks the winner, and every contest includes a month of Pro. `get_pricing` lists the tiers. Create the project with `contest: true` and a clear description, then call `publish_contest` with the `tier` the person picked.
- A published contest is public. Picking its winner with `select_winner` closes it, and the winner cannot be cleared.

## 7. Buying and paying

- A card is charged only when you call `purchase` or `publish_contest`, or by the auto top-up the person turned on themselves. Tell the person what it costs and what they get, and call it only after they say yes.
- To add funds, call `purchase` with `product: "api_balance"` and `amount_usd`: whole dollars, 50 or more. It returns a Stripe Checkout link for the person to pay; the balance is there as soon as they do. On that page they can also turn on auto top-up, which refills the balance when it runs low. The balance does not expire.
- `purchase` also sells a month of Pro (`pro_month`) and credit packs (`credit_pack` with a `quantity`). Those are for searching on namestation.com and do not pay for these calls. A month of Pro does not renew; credit packs are for accounts already on a paid plan.
- A naming contest (`publish_contest`) can be paid with Stripe machine payments (MPP) when your client has them: the first call returns a payment request (`payment_required`), your MPP client pays it and repeats the same call with the same arguments. Without MPP, call with `payment_method: "checkout_link"` and give the person the Stripe Checkout link. NameStation delivers as soon as they pay.
- `get_purchase` shows whether it went through: pass the `purchase_id`, or a checkout link's `checkout_id`, as `purchase_id`. Do not buy again while one is pending.
- Only an owner or admin of the account can buy. If the result says the connection may not buy, tell the person how to allow it, as the result says.

## 8. Answer a naming request on Reddit, X, Quora, LinkedIn, Indie Hackers, or NamePros

When the user points you at a public post where someone asks for name ideas (or asks you to find such posts):

1. Read the post. Work out what is being named, who it is for, the tone, and any domain or budget mentioned. If it is not really a request for names, say so and stop.
2. Call `find_available_domains` with that brief. If the poster likes a domain that is taken, call `find_alternatives` on it instead. If they have a budget for a premium domain, add `search_aftermarket`.
3. Keep the 5 to 8 best, run `check_trademarks`, and drop any marked `risk`.
4. Call `save_name_list` with those names, a one-line note each, and the post URL as `source_url`. The share link is tagged for that platform. Pass `campaign` and `content` (short slugs such as `repeat_naming_agencies` and `agency_demo_01`) when you are tracking a specific effort.
5. Draft a reply under 120 words that reads like a helpful person, not an ad: 3 to 5 names with a short reason each, then the share link. No hashtags, no emojis, no hype.
6. Show the draft to the user. Never post it yourself.

The MCP prompt `answer_naming_request` takes a post URL and asks for a draft reply. It does not post anything.
