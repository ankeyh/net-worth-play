# Net Worth, Wealth Master Edition

A board-plus-app finance game that teaches assets, liabilities, and the stock market — played as a physical board combined with an app, Dungeons & Dragons style.

**Play it live: https://ankeyh.github.io/net-worth-play/**

**This game is NOT based on Cashflow 101/202.** Cashflow was only the closest existing game found during a competitive check. Net Worth is its own design: a D&D-style Wealth Master, a free-roam district map, and free-form moves priced by the app.

## The idea

The board is for social, tactile play. The app is the Wealth Master (game master): it runs your live balance sheet, stock prices, dividends, interest, and passive income vs. expenses. You win by reaching financial freedom — passive income covering your expenses — not by bankrupting the other players.

## How it plays

- **Character sheet:** pick a profession as your class, plus background, flaw, goal, and reputation. Six skills: Negotiation, Analysis, Hustle, Credit, Reputation, Resilience.
- **Free-form moves:** describe any move you want to try. The app prices it (cost, upside, downside, time, Difficulty) and you roll a d20. Four degrees of success, including success at a cost and failure with a twist.
- **8-district map:** roam freely — Downtown Deals, The Exchange, Startup Hub, Bank Row, University, The Suburbs, Market Square, and The Wilds. Travel is free; a matching district gives +1 to your roll. The Wilds is harder (+1 Difficulty) but pays ×1.4 and crits on 19–20.
- **Campaigns:** 6-month seasons (about 1 hour each) that link into a 24-month campaign. Three ready arcs: Survive the Crash, The Startup Saga, and The Housing Boom. Chapters run Easy Money (months 1–2), Cracks (month 3), The Crash (months 4–5), The Rebuild (month 6).
- **Factions:** The Bank, The Landlords, The Startup Founders, City Hall, and The Market Traders. Standing runs −3 to +3, with favours, faction debt, quests, and contracts.
- **Table fun:** monthly hot-deal auctions, pitch battles (pitch a startup to the other players, who invest $1,000 or $2,500 for an equity stake), secret goals, alliances, syndicate buys, and betrayal. Bots can offer syndicates and rarely betray.
- **Titles and achievements:** 20 achievements (Shark, Landlord King, Comeback Kid, Pitch Magnet, Betrayer, Financially Free, and more) that unlock live for humans and bots. They grant collectible titles and are bragging rights only — no effect on cash, net worth, or the Freedom Meter.

## How to play

Open https://ankeyh.github.io/net-worth-play/ in any browser — no sign-up, no install. Or open `index.html` locally. No server or database needed — the whole game is one self-contained page. Solo vs. bots, or pass-and-play with 2–4 humans. Season · 6 months is the default length.

## Status

Playable prototype, v0.6. Balance pass (Dec 11): shorts capped with a borrow fee; pitching and selling no longer create money; raises and learning capped; market moves buy real shares; professions equalised; the first seat rotates; the winner without freedom is the biggest net-worth growth. Freedom is judged at month-end against a target scaled to game length (about $1.3k/mo passive in a 6-month Season, $2.9k at 12 months, $5.2k at 20, $7.6k at 30). Alliances now cost something (mutual aid from the richer ally, +1 only on joint-work moves, 3-month lockout after a betrayal) and betrayal pays more (20% of the ally's cash up to $1,500, plus the shared syndicate duplex). Bots now pick moves by expected value instead of at random. Playtest with real people is the next step.
