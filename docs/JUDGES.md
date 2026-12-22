# QuickBite: install and test (for judges)

QuickBite is a fictional home cloud kitchen network. Customers and home-kitchen merchants use one Telegram bot;
everything behind it runs on Forge inside Jira and Confluence, with Rovo agents answering questions. All kitchens,
riders, people and orders are invented; rider movement is simulated.

You need: a Jira Cloud site where you are an admin (Confluence and Rovo only for the optional step 5), and a
Telegram account (phone app or https://web.telegram.org).

## 1. Install (2 minutes)

1. Open the installation link from the Devpost submission and install QuickBite on your site (Jira; Confluence if
   offered).
2. Create a Jira project for the orders, any template, for example key **QB**.
3. In Jira, open **Apps > QuickBite HQ**. Go to the **Setup** tab, enter your project key, and Save.

## 2. Your own Telegram bot (3 minutes)

Each site uses its own bot, so your tests never mix with anyone else's.

1. In Telegram, message **@BotFather**, send `/newbot`, and pick any name and username.
2. Copy the token BotFather sends (you can paste its whole message).
3. In **QuickBite HQ > Setup > Telegram**, paste it and click **Save token**. QuickBite checks it with Telegram and
   keeps it as an encrypted secret for your site only; it is never shown again or logged.
4. Click **Connect Telegram bot**. The bot is renamed QuickBite and its "/" menu is set.

## 3. Be a merchant and a customer (one Telegram account can be both)

1. HQ > Setup > **Kitchen partners** shows a code for each kitchen, for example `Amma's Kitchen: /kitchen 7K2PQX`.
2. In your bot: `/start`, then send that line, `/kitchen 7K2PQX` (your code). You are now Amma's Kitchen.
3. Count stock: `stock dosa 20, rice batter 3kg, boxes 30, bags 10`, then `/stock`.
4. Record a purchase: send any photo (the bill), then `bought rice batter 2kg`.
5. Switch to customer: `/customer`. Order: `add 2 dosa`, check out, share a location in Indiranagar (or **Pin on
   map**), choose cash, **Place order**.
6. Switch back: `/merchant`. Tap **Accept** on the offer. `/stock` now shows what is held.
7. In **HQ > Live orders**, click the order's next step until **Delivered** (HQ stands in for the rider).
8. As the customer: under the delivery message tap **Report a problem > Less than the portion**, type `240 g`
   (refund by rule, with the reason), then type `my dosa was spoiled` and **Raise a claim** (food safety: refund,
   batch blocked, other orders recalled or warned).
9. In **HQ > Live orders > Claims**, type a finding and click **Batch cleared: release** or **Batch unsafe**.

Also try: `/help`, `the kebab is missing`, `chicken unavailable today` (merchant), and the **Six Sigma** tab.

## 4. What works without Rovo

Everything in step 3: ordering, top-3 kitchen offers, stock and atomic reservation, batch traceability, claims and
food-safety recall, the quality gate, HQ, Six Sigma. Questions to departments ("what's your refund policy?") are
filed as Jira work items with their department label; without step 5 they wait there for a person.

## 5. Optional: Rovo agents answer customers (10 minutes, uses Rovo credits)

1. **Confluence:** create a space and four top-level pages with the text in `docs/confluence/` (Six Sigma rules,
   Customer refunds, Home kitchen payouts, Rider pay and safety). In HQ > Setup, set the rules page and each
   department's pages.
2. **Rovo Studio:** create three agents, each with one knowledge source, the matching page:
   **QuickBite Support** (Customer refunds), **QuickBite Kitchen Partners** (Home kitchen payouts),
   **QuickBite Delivery** (Rider pay and safety).
3. **Jira automation:** create the three rules in `docs/automation/quickbite-rules.json` (Project settings >
   Automation > Create rule). Each is: *Work item created* → *JQL condition* `labels = qb-support` (or
   `qb-partners`, `qb-delivery`) → *Use Rovo agent* with the instruction shown → *Comment on work item*
   `{{agentResponse}}` → *Send web request* POST to the **Agent reply URL** shown in HQ > Setup, header
   `X-QuickBite-Secret` = the **Hook secret** shown there, body `{"issue":"{{issue.key}}"}`.
4. Ask the bot a question, for example "how long do refunds take?". The agent's answer comes back to Telegram in
   about 20 to 40 seconds (a 5-minute sweep is the backup).

## Notes

- Payments: only cash on delivery; no real payments are taken.
- The bot replies only in private chats.
- Questions: see the Devpost page.
