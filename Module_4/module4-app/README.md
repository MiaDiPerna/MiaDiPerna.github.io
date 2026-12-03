# SeatSync

**MGMT 342, Module 4 Build. Mia DiPerna. Fall 2026.**

SeatSync is a phone app for the operations manager of a professional sports team. The team sells tickets on several websites at once, and no single place shows the combined total. The manager types in each website's sales, and SeatSync shows one total per game, warns when a game has 10% of seats or fewer left, and flags any website whose payout doesn't match its sales.

**Why this problem:** I want to work on the business side of sports, in a front office, in operations or in ticketing, and keeping an accurate ticket count across every website is a problem I would face in that job. SeatSync would cost a team $6,000 a year (reasoning in `solution.md`).

## How to run the app

The app and the website are one file. You don't need to install anything.

**On a computer**
1. Open the `seatsync` folder.
2. Double-click `index.html`. It opens in your web browser (Chrome, Edge, Safari or Firefox).
3. Click **Open SeatSync**. The app opens full screen. You can also use it right on the page, inside the phone picture.

**On a phone screen**
- **Easiest:** on your phone, type **miadiperna.github.io/seatsync** (all lowercase) and tap **Open SeatSync**. The full link is https://miadiperna.github.io/Module_4/module4-app/seatsync/ (the capital M in `Module_4` matters if you type it).
- **From this folder:** open `seatsync/index.html` in Chrome or Edge on a computer, press **F12**, then press **Ctrl+Shift+M** (Cmd+Shift+M on a Mac) to switch to a phone-sized screen, and reload the page.
- **Put it on your home screen like a real app:** open the online link above on your phone.
  - **iPhone (Safari):** tap the Share button, then **Add to Home Screen**.
  - **Android (Chrome):** tap the ⋮ menu, then **Add to Home screen** or **Install app**.

  SeatSync gets its own icon, opens straight into the app with no browser bars, and keeps working with no internet after the first time. This works only from the online version; phones don't allow it for a file opened from a folder.

**No internet?** Everything works offline. Only the fonts need the internet; without it, the page uses your computer's standard font.

### Try it in 2 minutes

**Want a quick look first?** On the first screen, tap **Try with example data**. SeatSync fills in 4 games and 3 payouts with made-up numbers, showing the 10% warning, an oversold game, a game with no counts yet, and a flagged payout. Tap **Clear it and start my own** on Home to empty it, then follow the steps below.

1. **Your websites:** type `Team website`, tap **Add**, then add `Ticketmaster`. Tap **Continue**.
2. **Home:** tap **+ Add game**. Enter `vs. Harbor City`, any date, and `1000` total seats. Until you enter ticket counts, the game says "Ticket counts not entered yet."
3. **Game:** type `600` for Team website and `320` for Ticketmaster. Tap **Save**. The total shows 920 sold and 80 seats left, the 10% warning appears, and the game shows "Updated today" with the time.
4. **Fix a mistake:** tap **Edit game name, date or seats**, change the seats to `2000`, and tap **Save changes**. Seats left becomes 1,080 and the warning goes away.
5. **Oversold:** open the game again and change Ticketmaster to `1500`, then tap **Save**. A red "Oversold by 100 seats" warning appears, because 2,100 tickets were sold for 2,000 seats. Change it back to `320`.
6. Tap **Back to Home**. Each game shows its totals and when its numbers were last updated.
7. **Payouts:** tap Team website. Enter `50000` sold and `48750` paid. Tap **Save**. It's marked **Flagged**. Tap it to see the $1,250 difference.
8. **Invite staff:** enter an email. Your email app opens with an invite already written.

### Good to know
- Your numbers are saved in your browser on that device only. Nothing is sent anywhere. To start over, remove the websites and games in the app, or clear the browser's data for the page.
- **Invite staff** writes an email with a link to the app. When the app is opened from this folder, that link points to a file on your own computer, so send invites from the online version (link above) if you want them to work for someone else.

## What's in this folder

| Deliverable | Files |
|---|---|
| **Web app** | `seatsync/index.html`: the five screens (Your websites, Home, Game, Payouts, Invite staff), built only from what `solution.md` lists. `seatsync/manifest.webmanifest`, `sw.js` and the icon files let it be installed on a phone's home screen and work offline. |
| **Website** | `seatsync/index.html`: one page with everything together: the app, the commercial, the business case (problem, costs, evidence with sources), and the other videos. Built from `web-page.md`. `SeatSync-Website.html` is the same page as one self-contained file, with every video and image built in, so it works even on its own. |
| **Video** | `media/ad/seatsync-ad.mp4`: **the commercial** (45 seconds, made with Claude from `ad-script.md`). It plays on the website, near the top. See "Videos" below for the extras. |
| **Business case** | `problem.md`: who has the problem, what it costs them, and how they'd know it's solved. `evidence.md`: the sources, survey results, and what's still missing. |
| Planning | `survey.md` (the survey I sent), `solution.md` (the app plan), `web-page.md` (website copy), `ad-script.md` (the commercial's script). |
| Submission | `SeatSync-Module4-Submission.txt`: the text I submitted to Canvas, with links. |

### Videos
| File | What it is |
|---|---|
| `media/ad/seatsync-ad.mp4` | **The commercial.** 45 seconds, funny tone, following `ad-script.md`. Remade on Dec 1 so the app scene shows what the real app does; my name credit added to the end card on Dec 3. |
| `media/ad-short/seatsync-ad-short.mp4` | A 12-second loop cut from the commercial, for social media. The last frame matches the first, so it loops cleanly. On the website under "More videos." |
| `media/ad-app/seatsync-app-ad.mp4` | A 20-second recording of the real app being used. On the website under "More videos." |
| `media/showreel/showreel.mp4` | A 15-second showreel made from the class prompt. On the website under "More videos." |
| `media/ad-quick/seatsync-ad-quick.mp4` | An early draft (Nov 12) where Claude made most of the design choices. It still shows seats disappearing from other websites automatically, which the final app doesn't do, so it's not on the website. I kept it in the folder to show how the commercial changed. |

Each video's folder holds the HTML it was drawn from and the script that recorded it (`render.js`), so it can be re-made. The music and sound effects are from Mixkit.

## How I used agents

I built SeatSync with Claude, working as a team of agents. I made the decisions, and the agents did the research, building and checking.

- **Rules for the agents.** `CLAUDE.md` in this folder tells every agent how to work on this project:
  - keep every file consistent with `problem.md` and `solution.md`
  - cite every claim in `evidence.md`
  - never invent statistics, quotes or sources (leave a TODO instead)
  - build only the screens in `solution.md`
  - ask me before any big decision
- **Planning (Nov).** Claude helped me fill in the class templates in order: `problem.md`, `evidence.md`, `survey.md`, `solution.md`, `web-page.md`, then `ad-script.md`. Each step was built on the one before.
- **The app and website.** Claude Code built `seatsync/index.html` from `solution.md` and `web-page.md`. After every change, a test script drove the real app at phone size and checked for errors. It also ran from the unzipped submission and with the internet turned off.
- **The videos.** Claude drew each video as an HTML animation, then recorded it frame by frame with Playwright and ffmpeg. Four prompts in class (Session 25) made the quick version, the full commercial, the 12-second cut and the showreel. On Dec 1 Claude remade the commercial's app scene after we found it no longer matched the app.
- **Research.** On Dec 1 two research agents worked in the background while the app and video were being fixed:
  - One searched for real sources to fill the gaps in `evidence.md`.
  - The other looked for ticket-operations job postings.
  - Each had to open every page and quote it exactly. Sources they couldn't open went under "Could not verify" instead of being used.
  - I then had the job-posting quotes checked word for word against the downloaded postings.
- **Review.** Claude reviewed all four parts against the rubric and found problems I then decided how to fix:
  - a missing README
  - a commercial and website promising features the app had dropped
  - a broken live link
  - an unfinished business case
- **What stayed my call:**
  - the problem
  - switching to typing numbers in
  - which features to add, and which to leave out
  - the price
  - the funny tone
  - what goes on the public website

## Decisions I made

- **Typing the numbers in instead of connecting to ticket websites.** My first plan had SeatSync log in to each ticket website and take sold seats off the others automatically. That would need each website's permission to read and change its sales data, and pro teams are often tied to one ticketing company's contract (`evidence.md`, source 1). So on Nov 17 I changed the working app to have the manager type the numbers in. On Dec 1 I updated the website wording ("one ticket count," not "live") and remade the commercial's app scene to match.
- **Keeping the app small on purpose.** It has exactly five screens. `solution.md` lists 13 things it does not do, such as selling tickets, setting prices, scanning tickets, or sending notifications by itself.
- **Four additions on Dec 1, each tied to the problem.** A red "Oversold by N seats" warning appears when the websites together sell more tickets than a game has seats, since overselling is the first cost in `problem.md`. Because the manager types numbers in, the count is only as fresh as the last time someone saved it, so each game now shows when its numbers were last updated, which supports the "Freshness" goal in `problem.md`. A game's name, date or seats can be edited, so a typo no longer means deleting the game. And SeatSync can be installed on a phone's home screen and works offline, so it acts like a real phone app and still opens if the internet drops.
- **An example data button (Dec 3).** Someone opening SeatSync for the first time saw an empty screen and had to type before anything showed up. **Try with example data** fills in 4 games and 3 payouts with made-up numbers so every screen and warning can be seen in one tap, and it's clearly labeled as example data with a button to clear it.
- **Being honest about weak evidence.** My survey got only 2 answers, from people who haven't done the job, so I didn't let it change the plan, and `evidence.md` labels those answers as guesses. Sources I couldn't open and check are listed separately instead of used, and every source is labeled with who wrote it, since many are companies that sell ticketing software.
- **My take.** The feature that matters most to an operations manager is the oversold warning, because overselling costs real money and angry fans on game day, and it's the first cost in my problem statement. My favorite part of this project was researching the evidence: finding real examples, like the Atlanta Dream selling seats twice, that showed the problem is real.
- **A funny commercial.** Ticket counts and spreadsheets are dry, so the commercial opens with a manager juggling three phones and selling the same seats twice. It ends with "A Mia DiPerna production · MGMT 342."
