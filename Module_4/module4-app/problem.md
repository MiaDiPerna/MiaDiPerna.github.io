# The problem
A sports team sells tickets on several online platforms at once, and no single place shows the combined total. The operations manager can't get a clear, current count of tickets sold.

**Why I chose this problem:** I want to work on the business side of sports, in a front office, in operations or in ticketing. Keeping an accurate count of tickets across every website is a problem I would face in that job.

## Who has it
The operations manager of a professional sports team, who is responsible for ticket sales. The missing count causes problems at every stage of the season:
- **Game week:** deciding on promotions, staffing, and whether to release more seats.
- **Game day:** last-minute online sales come in fast on several platforms before doors open.
- **After the game / end of month:** matching each platform's payout to what it actually sold.
- **All season:** regular sales reporting to team leadership.

## What it costs them
Mainly money, lost in three ways:
- **Overselling:** the platforms together sell more tickets than there are seats, and the team pays for refunds, upgrades, or comps.
- **Empty seats:** the team thinks a game is close to selling out, stops promoting it, and seats go unsold.
- **Missed revenue:** sales aren't reconciled, so money that platforms owe the team is missed or delayed.

It also costs **staff time**: combining numbers from separate systems by hand takes hours.

**Rough numbers** (details and sources in `evidence.md`):
- **Empty seats:** one estimate puts the Kansas City Chiefs' loss at about **$2.16 million per home game** from unfilled seats. This counts all empty seats, not only those caused by bad counts.
- **Overselling:** when the WNBA's Atlanta Dream sold some seats twice in 2024, it paid for refunds, free tickets, a meal, and a postgame on-court experience. No dollar total was published. A ticket-count error at the Savannah Bananas was estimated to cost up to **$7 million** in free tickets in the worst case.
- **Staff time:** after automating, Maryland Athletics reported **90+ hours a year** saved on pricing alone, "hundreds" more hours on reports, and **$75,000–80,000 a year** in operating costs.
- Still missing: a per-game dollar figure for overselling or missed payouts at a single team.

## How they handle it today
They pull sales data from each online platform into spreadsheets and combine it by hand.

The platforms differ by team and league. An MLB team, for example, can sell through its own website and app, SeatGeek (MLB's official resale marketplace), and StubHub and other authorized marketplaces, all at the same time. NFL teams use Ticketmaster, and the NFL is opening season-ticket resale to other marketplaces.
## Why that falls short
Each platform reports separately, so there isn't always one clear total. Combining the numbers by hand is slow, and the result is out of date as soon as it's finished. That opens the door to overselling and missed payouts.
## How they would know it is solved
- **Speed:** the manager can see the total ticket count across all platforms in under a minute, without any spreadsheets.
- **Freshness:** the manager can bring the count up to date in a few minutes whenever it matters, such as game week and game day, so a game close to selling out is caught before the platforms oversell it.
- **Revenue:** every platform's payout is matched to its sales, with nothing missing at the end of the month.