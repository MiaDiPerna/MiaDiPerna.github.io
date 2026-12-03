# The solution

> Based on the interviews from 2026-11-10. The survey answers came in on Nov 12 (2 responses, see `evidence.md`). They didn't change this plan, because neither respondent has done the job, so their answers were guesses. Revisit the plan if someone who works in team ticketing or operations answers.

## In one sentence
**SeatSync** is a phone app for the operations manager of a professional sports team. The manager types in ticket sales from every website the team sells on, and SeatSync shows one total, warns when a game is close to selling out, and checks that each website pays what it owes.

## What someone does with it

**First time only:**
1. Open SeatSync.
2. Type in the name of each website the team sells tickets on.
3. The manager invites staff by email. SeatSync opens the manager's email app with an invite and a link to SeatSync already written.

**Checking sales:**
1. Open SeatSync. Home shows each game with tickets sold and seats left across all websites.
2. Tap "Add game" to add a game: its name, date, and total seats.
3. Tap a game, type in how many tickets each website sold, and tap Save. The game shows when its numbers were last saved (for example, "Updated today, 3:42 PM").
4. When a game reaches 10% of seats left, SeatSync shows a warning on Home and on the Game screen. The manager then takes the remaining seats off each website by hand.

**Checking payouts:**
1. Open Payouts.
2. For each website, type in what it sold and what it paid.
3. Each website shows "Matches" or "Flagged."
4. Tap a flagged website to see what it sold, what it paid, and the difference.

## The screens

**1. Your websites** (first time, or from "Edit websites" on Home)
- **Shows:** the list of websites the team sells tickets on.
- **Type a name and tap Add:** adds a website.
- **Tap Remove:** removes a website and its numbers.
- **Tap Try with example data** (only before any websites are added): fills in 4 websites, 4 games and 3 payouts with made-up numbers, so someone can see every screen right away. Home then shows a note with **Clear it and start my own**, which empties everything.

**2. Home**
- **Shows:** each game, with tickets sold and seats left across all websites, and when its numbers were last saved ("Ticket counts not entered yet" if never).
- **Shows:** a warning for any game with 10% of seats or fewer left, or a red "Oversold by N seats" warning if the websites together sold more tickets than the game has seats.
- **Tap Add game:** type the game's name, date, and total seats.
- **Tap a game:** opens the Game screen.
- **Tap Payouts:** opens the Payouts screen.
- **Tap Invite staff:** opens the Invite staff screen.

**3. Game**
- **Shows:** total sold and seats left (with the 10% or oversold warning when it applies), then a box for how many tickets each website sold.
- **Type the numbers and tap Save:** updates the total and the "Updated" time.
- **Tap Edit game name, date or seats:** fix the game's name, date, or total seats.
- **Tap Delete this game:** removes the game.
- **Tap back:** returns to Home.

**4. Payouts**
- **Shows:** each website's sales, its payout, and "Matches" or "Flagged."
- **Tap a website that isn't entered yet, or Edit amounts:** type what it sold and what it paid.
- **Tap a flagged website:** shows what it sold, what it paid, and the difference.

**5. Invite staff**
- **Shows:** the staff who have been invited.
- **Tap "Invite":** type a staff member's email, and SeatSync opens the email app with the invite written.

There are only these five screens. Everything is saved on the phone or computer it was typed into.

**On a phone (added Dec 1):** from the online version, SeatSync can be added to the home screen. It then opens straight into the app with its own icon, and works with no internet once it has been opened online.

## What it does not do
SeatSync does only the things in the one-sentence description. It does not:
- log in to or connect to ticket websites (the manager types the numbers in)
- take sold seats off other websites (the manager does this by hand)
- send phone notifications or emails by itself
- give staff their own login, or share numbers between phones
- sell tickets
- set or change ticket prices
- count box office or walk-up sales (online websites only)
- scan tickets at the gate
- contact fans or do marketing
- make charts, reports, or predictions
- show any warning other than the 10% seats-left warning and the oversold warning
- support more than one team
- replace the team's ticketing system

Anything not listed in "The screens" is not part of SeatSync.

## Where the information comes from

**What the manager types in:** the name of each ticket website, each game's name, date, and total seats, how many tickets each website sold per game, what each website sold and paid, and the email of each staff member to invite.

**What the app works out:** the combined total, seats left, when each game's numbers were last saved, when a game hits 10% of seats left, when a game is oversold and by how many seats, and which payouts don't match their sales.

---

## Notes kept from earlier drafts (not part of the template)
- **Pricing:** **$6,000 a year per team** ($500 a month).
  - **Why this price:** University of Maryland Athletics reported saving $75,000-80,000 a year after automating manual ticketing and reporting work (`evidence.md`, source 18). SeatSync costs less than 10% of that, so even a small share of that time back covers it.
  - **Who can afford it:** it's low enough for college and minor-league teams, not only pro teams with big budgets.
  - **What it protects against:** one oversold game can mean refunds, free tickets and make-goods for every affected fan (`evidence.md`, source 20).
  - **Not tested yet:** whether teams would pay this. That would be part of the interviews in "How I'd test this next" (`evidence.md`).
- **Why not an all-in-one system like Fever:** no switching websites, cheaper, and a simple phone app built for the manager.
- **Risk:** connecting to ticket websites automatically (instead of typing numbers in) would need those websites to let outside apps read sales data. Automatic seat removal would also need permission to change listings. Because of this, the working version (Nov 17) has the manager type the numbers in.
- **Risk:** pro teams often have big ticketing contracts already. Ticketmaster currently has exclusive access to NFL season-ticket resale (see `evidence.md`), which could limit which websites SeatSync can connect to.
