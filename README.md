# Refgrow for Claude

![Refgrow, the distribution infrastructure for software](assets/refgrow.png)

**The distribution infrastructure for software.** [Refgrow](https://refgrow.com) connects software companies with the people, platforms and AI agents that bring them paying customers.

This plugin is for founders who have built a product and now need buyers. Claude reads your product, looks for places that already reach your customers, prepares the first messages for you to approve, and adds a partner program to your app so every sale is credited to the partner who brought it.

## What is inside

- **find-first-customers**: finds communities, comparison pages, creators and partners that fit your product, explains why each one fits and drafts a proposal. You approve everything before it is sent.
- **integrate-refgrow**: adds the tracking script, passes the referral code to checkout (Stripe, Paddle, Lemon Squeezy, Polar, Dodo Payments or Creem), adds the partner widget for signed-in users and proves it with a dry-run test sale.
- **Refgrow connector**: the hosted Refgrow server at `https://refgrow.com/mcp`. You sign in with your Refgrow account in the browser and pick one program.

## Install in Claude Code

```
/plugin marketplace add refgrow/claude-plugin
/plugin install refgrow@refgrow
```

Then run `/mcp`, choose refgrow and sign in. You need a Refgrow account, and the search tools need a plan or the free trial. See the [pricing page](https://refgrow.com/pricing).

## Try it

- "I just launched this app. Where are my first customers?"
- "Find pages that compare my competitors but don't mention us."
- "Add Refgrow to this project and test it."
- "Which partners have not brought a first visit yet?"

## Email and opt-outs

Emails to partners and invitations to your customers or to Partner Network members have an unsubscribe link, and people who unsubscribed are skipped. An email you send through this plugin needs your approval first. If the AI partner manager is on in your program, Refgrow also sends your partners its own onboarding emails, with the same unsubscribe link. Network invitations go only to partners who opted in to be invited.

The plugin does not email people found in a search. You contact them yourself. Drafts for people you don't know end with a line that says how to opt out, and anyone who declines or opts out is marked as dismissed and is not contacted again.

## Data and permissions

The connector sends the requests you ask for to refgrow.com, for the one program you picked. Searches send the public phrase or domain you search for to Refgrow's search provider. The dry-run test sale uses the Stripe CLI on your computer in Stripe test mode. Refgrow keeps your program data, including partner and customer emails you add, until you delete it or your account. The plugin has no hooks and no background scripts. Emails, invitations and program changes need your approval first. To disconnect, delete the connected app's key in Refgrow under Settings, API Keys.

[Privacy policy](https://refgrow.com/privacy) · [Documentation](https://refgrow.com/docs/mcp-server) · support@refgrow.com

## License

MIT
