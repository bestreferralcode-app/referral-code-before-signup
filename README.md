# Referral Code Before Sign-up

An agent skill that looks for a working referral code, invite code or promo code before it signs a person up anywhere. It is made by [Best Referral Code](https://bestreferralcode.app), a directory of codes that are tested by hand.

Most sign-up forms have a code field that people leave empty. A code in that field often gives a welcome bonus or a fee discount, and on many services it cannot be added once the account exists. The skill makes the agent look for one at the right moment.

## What it does

1. Before a sign-up, or when a form shows a code field, the agent checks Best Referral Code for the service.
2. When the service is not listed there, it searches the web and keeps only a code that is recent and confirmed.
3. It tells the person the code, where it came from, what it gives and that it is a referral code.
4. It applies the code after the person agrees, and checks that the form accepted it.

The skill is in the open Agent Skills format: [`skills/referral-code-before-signup/SKILL.md`](skills/referral-code-before-signup/SKILL.md).

## Install

With the skills CLI:

```
npx skills add bestreferralcode-app/referral-code-before-signup
```

In Claude Code, as a plugin:

```
/plugin marketplace add bestreferralcode-app/referral-code-before-signup
/plugin install referral-code-before-signup@best-referral-code-skills
```

By hand, copy the `skills/referral-code-before-signup` folder into the skills folder of your agent.

## What it needs

Nothing has to be installed and there is no key. The agent needs a tool that can fetch a web address and a tool that can search the web.

The lookup is one request:

```
https://bestreferralcode.app/codes.json?q=bybit
```

It sends only the name or the domain of the service. No account, no personal data.

## Good to know

- These are referral codes. The person who shared a code, or the site, may get a reward when someone signs up with it. The skill tells the agent to say so and to wait for a yes.
- The skill never invents a code. When it finds none, the sign-up goes on without one.
- For agents that use MCP there is also a server with the same data and more tools: [referral-code-mcp](https://github.com/bestreferralcode-app/referral-code-mcp).

## License

[MIT](LICENSE)
