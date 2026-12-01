# Evidence

Research for the problem in `problem.md`: a sports team selling tickets on several online platforms can't get one clear, current count of sales.

**About the sources:** most sources describing this problem are companies that sell ticketing software or data services, so they have a reason to make the problem sound big. Each finding is labeled with its source type. Sources 1–11 were checked against their pages on 2026-11-10, and sources 12–30 on 2026-12-01.

## Data

### 1. Teams sell on several platforms at once
- **MLB sells one team's seats through several marketplaces.** StubHub is MLB's "Official Direct Issuance Partner," which "will enable MLB to distribute primary ticket inventory through StubHub and other Authorized Ticket Marketplaces." *Company press release.* [12]
- **SeatGeek is MLB's official resale marketplace,** having become "the Official Ticket Marketplace of MLB." [13] It replaced StubHub in a reported deal "worth an average of $20 million per season." *League press release and news article.* [14]
- **A single team, several channels.** "The Cleveland Guardians and SeatGeek today announced a new partnership, making SeatGeek the Guardians' Official Ticket Marketplace." *League press release.* [15] The St. Louis Cardinals' page says SeatGeek is "seamlessly integrated" with "the MLB Ballpark app." *Team page.* [16] Together, these show an MLB team selling through its own app, SeatGeek, StubHub, and other authorized marketplaces at the same time.
- **The NFL is moving the same way.** "Rather than requiring season-ticket holders to list separately across different platforms to reach competing audiences," "eligible tickets can be listed once and distributed through multiple participating marketplaces." Ticketmaster currently has exclusive access to that resale inventory, and under the change "other authorized secondary marketplaces will gain access to season-ticket resale inventory from all 32 NFL teams." *News article.* [1]

### 2. Systems don't connect, and reports disagree
- **University of Minnesota Athletics:** its tools for "ticketing and transactional data … were loosely connected, and data was shared in only one direction." "Even answering simple questions, like how many tickets were sold and who received them, required hours of cross-platform data wrangling." *Vendor case study (AWS).* [17]
- **University of Maryland Athletics:** "Like many collegiate athletics programs, UMD Athletics faced fragmented data systems, time-consuming manual processes, and delayed insights." *Vendor case study (AWS), co-written by a Maryland staff member.* [18]
- **Ticketing industry:** venues "might use different vendors for ticketing, retail, CRM and marketing/fundraising, making data aggregation difficult" (Steven Sunshine, CEO of Ticketure). *Trade association page quoting vendor executives; not sports-specific.* [19]
- Box-office reports can conflict: "different reports can easily contain different data," and "time must be spent reconciling figures and working out which data is accurate." *Promoted content written by a ticketing software CEO.* [2]

### 3. Cost A: overselling
- **A real pro sports case.** In 2024 the WNBA's Atlanta Dream sold some seats twice: "some seats were duplicated, causing some patrons' tickets to be canceled." Affected fans got refunds, "standing room only tickets," "complimentary entry into the arena, along with a meal," "complimentary tickets to a future game," and "A postgame on-court experience." No dollar total or number of fans was given. *Local news.* [20]
- **What a ticket-count error can cost.** The Savannah Bananas told about 41,000 more fans than they had tickets for, in a "'completely messed up' seat-lottery bungle." The Atlanta Journal-Constitution estimated "the make-good would cost the Bananas more than $7 million in revenue" if every affected fan claimed every free ticket. *News; a worst-case estimate, not the actual cost, and a lottery error rather than overselling.* [21]
- Listing on several platforms splits your inventory, and "each one needs to be updated whenever a sale is made." Otherwise, "overselling becomes a real risk." *Vendor blog.* [3]
- Overselling "becomes a gate-day crisis and a refund program." *Vendor blog.* [4]
- A double booking can bring "refunds, card disputes, and a bad review." *Venue software blog, not about sports.* [5]

### 4. Cost B: empty seats
- Ticket Compare estimated the Kansas City Chiefs lost **$2,164,542 per home game** from "over 21,000 unfilled seats on average," at an average ticket price of "just a shade over $100." It analyzed "22 NFL teams that were unable to fill their stadiums," and "ten teams reported zero empty seats." *Analysis by a ticket comparison company, method not published.* [6]

### 5. Cost C: missed or mismatched payouts
- Payouts are based on net sales, which subtract ticketing fees and taxes from total revenue, and "refunds and chargebacks can also affect the total amount sent." Eventbrite "holds 20% of your net sales in reserve," paid out with the final payout. *Platform help docs.* [7]
- "A statement can show strong gross sales and a much smaller net payout," because of fees, refunds, chargebacks, and reserves. *Vendor blog.* [8]
- Payment "errors come from manual data entry, duplicate transactions, mismatched records across separate tools." *Vendor blog.* [9]
- A seller waited "over 2 months for ticket resale site to pay out $18,000 for sold Taylor Swift tickets" (StubHub). *Consumer news; one individual seller, not a team.* [22]

### 6. Cost D: staff time
- **Maryland Athletics:** "pricing decisions relied on manual weekly checks." After automating, it reports "90+ hours saved annually from automated pricing processes alone, and hundreds of additional hours recovered from eliminating manual report processing," plus "$75-80K in annual operating expense savings." *Vendor case study (AWS); self-reported figures.* [18]
- **Finance teams generally:** "At least three-quarters (75%) of finance teams dedicate a minimum of five to six hours each week" to recreating financial reports, "equating to up to 24 hours a month," and "93% of finance teams use multiple software tools." Survey of "500 finance professionals in Europe and North America." *Vendor survey; about report-building, not ticketing.* [23]

### 7. It reaches smaller teams too
- **College:** Minnesota and Maryland (section 2). "Every ticket sold to a University of Minnesota athletic event changes hands an average of three times." [17]
- **High school:** "Ticketing data lives in one place," and "the result is manual reporting, disconnected insights, or decisions made without the full picture." *Vendor blog.* [24]

### 8. Reconciling ticket sales is a written part of the job
Job postings show, in employers' own words, that ticket staff reconcile sales, produce sales reports, work with third-party ticket platforms, and use Excel. *Job postings. The wording was captured through a page-summary tool on 2026-12-01; open each link to check the exact words before quoting them elsewhere. Postings expire.*
- **The A's (MLB), Director, Ticket Operations:** "Conduct end-of-event financial audits, including credit card reconciliations and daily sales reporting"; "Maximize the utility of the MLB Ballpark App, CRM, and third-party vendor platforms"; "manage secondary market relationships"; requires "Demonstrated experience managing ticketing revenue reconciliation" and "strong working knowledge of Excel." [27]
- **Monumental Sports & Entertainment (Washington Capitals, NHL), Senior Director, Ticket Operations:** "Reconcile ticket sales revenue for the Washington Capitals"; "Work directly with Accounting department on settlements for all home games throughout the season"; "Collaborate with third-party vendors." [28]
- **La Salle University (college), Manager, Athletic Ticket Sales and Operations:** "daily reconciliation of ticket sales, event audits, and reporting"; "Coordinate with third-party ticket vendors, including group ticket platforms." [29]
- **Villanova University (college), Assistant Athletics Director for Ticket Operations:** "Coordinate with the Business Office to reconcile Ticket Office financials"; "Run reports including … daily/weekly fiscal year reports"; "Coordinate with third party ticket vendors." [30]

**What this shows, and what it doesn't:** reconciling sales and coordinating with outside ticket platforms is a routine, written duty at pro and college teams. None of these postings says the work exists *because* sales are spread across several websites with no combined total, or mentions double-sold seats. That link is my inference, not something they state.

## Could not verify (removed from Data)
These sources blocked access or couldn't be opened, so their claims aren't used. Open them in a browser and add a claim back only if the page says it.
- Orion Innovation league case study (claimed: ticket data spread across systems limited visibility, and finance couldn't reconcile payments): https://www.orioninnovation.com/insights/case-studies/bringing-control-and-visibility-to-league-wide-ticket-operations/
- TouchNet college athletics blog (claimed: separate systems for ticketing, point-of-sale, and access force manual reconciliation): https://www.touchnet.com/trends/blog/2025/05/27/rethinking-commerce-and-access-in-college-athletics
- ScienceDirect study (claimed: NFL teams could sell about 20,000 more seats per game): https://www.sciencedirect.com/science/article/abs/pii/S1441352312000435
- ResearchGate MLB resale study (claimed: resellers cut prices sharply on game day): https://www.researchgate.net/publication/368935878_Does_time_matter_How_major_league_baseball_secondary_market_sellers_make_ticket_pricing_decisions
- Mastercard/Javelin research (claimed: a chargeback costs a merchant about $128 in fees and internal costs). Every Mastercard page was blocked.
- SportsBusiness Journal, March 30, 2022 (claimed: NFL teams leaving Ticketmaster face "a significant penalty"). The site couldn't be opened.
- Tickets.com case study on the San Jose Giants (minor league). The page returned an error.

## Gaps (still no good evidence)
- TODO: **How common the problem is.** No survey of team ticketing or operations staff was found, and my own survey [11] had only 2 responses from people who haven't done the job. See "How I'd test this next" below for how I'd close this gap.
- TODO: **A team-level dollar figure for overselling or missed payouts.** The Atlanta Dream case [20] shows what overselling costs (refunds, comps, make-goods) but gives no total. Payout sources explain how money goes missing, not how much a team loses.
- TODO: **Weekly hours spent reconciling ticket sales.** Minnesota says "hours" [17] and Maryland gives yearly totals [18], but there's no weekly figure for ticket reconciliation specifically.
- TODO: **Empty seats caused by bad counts.** The Chiefs figure [6] counts all empty seats. Nothing links empty seats to unclear sales counts specifically.
- TODO: **Minor-league and club teams.** College and high school evidence was found; nothing reliable for minor-league or club teams.

## User research

### Survey results
A 5-question Google Forms survey (questions in `survey.md`) got **2 responses**. **Neither respondent has done this job.** They don't work in team ticket sales or operations, so their answers are guesses, not reports of what actually happened. With only 2 people, the results also can't show how common anything is. Treat them as weak evidence. They don't confirm or rule out any part of the problem. *Survey responses.* [11]

| Question | Answers (out of 2) |
|---|---|
| 1. Do you sell on more than one website, and is it hard to know your total sales? | Yes: 1 · Sometimes: 1 · No: 0 |
| 2. How often do you have a problem knowing your sales? | Every game: 0 · A few times a season: 1 · Rarely or never: 1 |
| 3. What does it cost you when it happens? (check all that apply) | Sold more tickets than seats: 1 · Empty seats we didn't expect: 1 · A website paid less than expected: 0 · Takes a lot of staff time: 0 · None of these: 0 |
| 4. How do you add up your total sales today? | A spreadsheet: 2 · Check each website one by one: 0 · Other: 0 |
| 5. Anything else you'd like to share? (optional) | 1 answer: "No" |

**What the respondents guessed:**
- Both guessed that knowing the total sales is at least sometimes hard (Q1).
- Neither guessed it happens every game. One guessed a few times a season, and one guessed rarely or never (Q2).
- One picked overselling, and one picked unexpected empty seats (Q3). The summary doesn't show whether those came from the same person or from different people.
- No one picked being underpaid by a website or losing a lot of staff time (Q3).
- Both picked a spreadsheet as the way to add up sales (Q4).
- No quotes or dollar figures were given.

### What fills the gap for now
This project doesn't include answers from people who do the job. The closest substitutes are the two college case studies, where athletics departments describe their own situation:
- **Minnesota** says its ticketing tools were "loosely connected," and that simply knowing "how many tickets were sold and who received them, required hours of cross-platform data wrangling." [17]
- **Maryland** describes "fragmented data systems, time-consuming manual processes, and delayed insights," and "manual weekly checks." [18]

- **Job postings** from the A's (MLB), the Washington Capitals (NHL), La Salle and Villanova list reconciling ticket sales and working with third-party ticket platforms as part of the job (section 8). [27–30]

The case studies were published by AWS, a company selling the fix, so they likely make the problem sound as big as possible. The job postings are employers' own words, but they describe the task, not how painful it is. They match the problem in `problem.md`, but they come from college programs, not pro teams, and they don't say how often it happens.

### How I'd test this next
If SeatSync went further, the next step would be to check the problem with the people who have it, before building anything more.

- **Who:** ticket operations and box office staff at pro teams, plus a few at minor-league and college teams to see whether smaller teams have the problem too.
- **How many:** at least 5 short interviews (15 minutes each) and 20 survey answers. Five interviews is enough to hear the same story repeat; 20 survey answers starts to show how common it is.
- **What to ask:** the 5 questions in `survey.md`, plus:
  - "Walk me through the last time you added up sales for one game. What did you open, and how long did it take?"
  - "When was the last time you oversold a seat or found a payout that was wrong? What did it cost?"
  - "Does your main ticketing company already show sales from the other websites? If so, what's missing?"
- **What would prove me wrong:**
  - Most teams sell through only one company that already shows the combined total.
  - Oversells and wrong payouts almost never happen, or cost very little.
  - The finance department already reconciles payouts automatically.
  - Staff wouldn't type numbers in by hand, even if it saved time.
- **What would prove me right:** most people describe the spreadsheet routine in `problem.md` on their own, before I suggest it, and can name a recent oversell or a payout they had to chase.
- **What I'd change based on the answers:** if typing numbers in is a deal-breaker, look at whether any ticket websites let outside apps read sales data. If the problem is mostly payouts, make Payouts the main screen.

## Existing alternatives, and where they fall short
- **Spreadsheets:** what the manager in `problem.md` uses today, by pulling data from each platform and combining it by hand. Slow, and out of date as soon as they're finished (sections 2 and 6).
- **Shared-inventory ticketing platforms:** Fever says "multi-channel selling allows different ticketing providers to operate from a single shared inventory." *Vendor claim.* [10] **Falls short:** these mean switching the team's whole ticketing system, often under a long exclusive contract. FC Barcelona named Fever its "EXCLUSIVE TICKETING PROVIDER FOR THE CLUB'S FACILITIES" "for the next five seasons, until 30 June 2030." *Vendor press release.* [25] No price information was found.
- **League-wide resale systems:** the NFL's model lets a ticket be "listed once and distributed through multiple participating marketplaces." [1] **Falls short:** it covers season-ticket resale only, "Ticketmaster will remain the NFL's exclusive top-tier, or 'platinum,' secondary ticketing partner," "the NFL has not detailed how transaction fees will work across participating marketplaces," and "the league has not announced a specific date for the new distribution system to become operational." *News article.* [1]
- **Exclusive contracts in general:** the U.S. Justice Department's antitrust suit alleges Ticketmaster threatened "to pull future events if venues opt not to use Ticketmaster exclusively." *News about allegations, not findings; about concert venues, not sports teams.* [26]

**Where SeatSync fits:** it works alongside whatever websites the team already uses, so it doesn't require switching systems or breaking a contract. The trade-off is that the manager types the numbers in (see `solution.md`).

## Sources
1. TicketNews (Dave Clark), "Ticketmaster Keeps Top NFL Resale Role as League Expands Access for Competitors" (Oct 2026): https://www.ticketnews.com/2026/10/ticketmaster-nfl-resale-competitors-access/
2. The Stage, "When ticket sales grow, spreadsheets become a liability" (promoted content, Oct 2026): https://www.thestage.co.uk/promoted-content/when-ticket-sales-grow-spreadsheets-become-a-liability-ticketcrm
3. Evey Events, "Can You List Tickets on Multiple Sites": https://www2.eveyevents.com/blog/can-you-list-tickets-on-multiple-sites/
4. Webook, "What Breaks in a High-Demand Ticket On-Sale": https://webook.com/business/en/blog/high-demand-ticket-onsale-failures
5. Perfect Venue, "How to Avoid Double Bookings at Your Venue": https://www.perfectvenue.com/post/double-booking
6. Yahoo Sports, "Study Finds Which Surprise NFL Team Loses the Most Revenue From Empty Stadium Seats" (Sep 2, 2025): https://sports.yahoo.com/article/study-finds-surprise-nfl-team-141431775.html
7. Eventbrite Help Center, "Understanding your event payout amount": https://www.eventbrite.com/help/en-us/articles/111819/understanding-your-event-payout-amount/
8. TickPick, "When Do Ticketing Platforms Pay Organizers? Payouts Compared": https://www.tickpick.com/blog/organizer/ticketing-platform-payout-schedules
9. SquadUp, "Common payment challenges in live event operations": https://blog.squadup.com/common-payment-challenges-in-live-event-operations-and-how-to-fix-them
10. Fever, "All-in-One Sports Ticketing Software for Clubs & Stadiums": https://business.feverup.com/industries/sports-ticketing-software/
11. "Ticket Sales Counts" survey (Google Forms, responses as of Nov 12, 2026; 2 responses, neither from someone who has done the job). Questions in `survey.md`.
12. StubHub Newsroom, "Major League Baseball and StubHub Announce Direct Issuance Technology Partnership" (Sep 4, 2025): https://newsroom.stubhub.com/?p=735
13. MLB.com, "Major League Baseball Chooses SeatGeek as the League's Official Ticket Marketplace" (Feb 27, 2023): https://www.mlb.com/press-release/release-mlb-teams-with-seatgeek-02-27-23
14. Front Office Sports (Owen Poindexter), article on SeatGeek replacing StubHub as MLB's resale partner (Feb 27, 2023): https://frontofficesports.com/article/seatgeek-takes-stubhubs-spot-in-100m-deal-with-mlb/
15. MLB.com, Cleveland Guardians press release on SeatGeek as the team's Official Ticket Marketplace (Mar 20, 2025): https://www.mlb.com/press-release/press-release-cleveland-guardians-team-up-with-seatgeek-as-official-ticket-marketplace-partner
16. St. Louis Cardinals, "SeatGeek" tickets page: https://www.mlb.com/cardinals/tickets/seatgeek
17. AWS Public Sector Blog (Travis Cameron and Joe Mulford), "How the University of Minnesota Athletics built a unified data layer to drive fan engagement with AWS" (Jun 27, 2025): https://aws.amazon.com/blogs/publicsector/how-the-university-of-minnesota-athletics-built-a-unified-data-layer-to-drive-fan-engagement-with-aws/
18. AWS Public Sector Blog (Kaitlin Darby, Greg Grieff, John Tieso), "University of Maryland Athletics Transforms Fan Experience with AWS" (May 4, 2026): https://aws.amazon.com/blogs/publicsector/university-of-maryland-athletics-transforms-fan-experience-with-aws-a-data-driven-success-story/
19. INTIX (International Ticketing Association), "2026 Ticketing Trends – Part 3" (no date shown): https://intix.org/news/11523682
20. 11Alive (Dajhea Jones), article on the Atlanta Dream's refunds and compensation after a ticketing error (May 31, 2024): https://11alive.com/article/sports/wnba/atlanta-dream/atlanta-dream-issues-refunds-compensation-ticketing-error/85-51571b1d-6a9a-4c33-8f04-ca075b28f527
21. Atlanta Journal-Constitution (Adam Van Brimmer), article on the Savannah Bananas' free-ticket make-good (Feb 7, 2025): https://www.ajc.com/sports/a-7-million-mistake-savannah-bananas-offer-free-tickets-after-snafu/24ATIP7XVZDOXHGXBDNFG7OQYM
22. CTV News (Pat Foran), article: "Toronto student had to wait over 2 months for ticket resale site to pay out $18,000 for sold Taylor Swift tickets" (Feb 13, 2025): https://www.ctvnews.ca/toronto/consumer-alert/article/toronto-student-had-to-wait-over-2-months-for-ticket-resale-site-to-pay-out-18000-for-sold-taylor-swift-tickets/
23. insightsoftware, 2024 Finance Team Trends Report press release (Sep 10, 2024): https://www.insightsoftware.com/blog/insightsoftware-unveils-2024-finance-team-trends-report-organizations-navigating-ai-skill-shortages-data-integration-and-esg-reporting-in-an-evolving-industry/
24. PlayOn, "The True Cost of a Fragmented High School Athletics Tech Stack" (Feb 4, 2026): https://blog.playonsports.com/the-true-cost-of-a-fragmented-athletics-tech-stack
25. Fever Newsroom, press release on FC Barcelona naming Fever its exclusive ticketing provider (Aug 1, 2024): https://newsroom.feverup.com/en-US/240068-fc-barcelona-join-forces-with-fever-as-exclusive-ticketing-provider-at-the-club-s-facilities
26. CBS News (Robert Legare and Aimee Picchi), article on the Justice Department's antitrust suit against Live Nation and Ticketmaster (May 23, 2024): https://www.cbsnews.com/news/ticketmaster-livenation-antitrust-action-justice-department
27. The A's (MLB), "Director, Ticket Operations," job posting on JobsInSports (posted/updated 06/05/26): https://www.jobsinsports.com/content/jobs/index.cfm?jobId=453419891
28. Monumental Sports & Entertainment, "Senior Director, Ticket Operations," job posting on SportsTechJobs (about Oct 2026): https://sportstechjobs.com/senior-director-ticket-operations-monumental-sports-and-entertainment/6abf2c8532b147c4375e3262
29. La Salle University, "Manager, Athletic Ticket Sales and Operations," job posting (applications 11/11/2026–12/07/2026): https://lasalle.peopleadmin.com/postings/6475
30. Villanova University, "Assistant Athletics Director for Ticket Operations," job posting #20260432S (posted 09/11/2026): https://jobs.villanova.edu/postings/36820
