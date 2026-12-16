# My Studio Ledger

A free, simple program for artists to keep track of their paintings, sales, expenses and estimated quarterly taxes.

- Works in **Chrome or Edge** on a Windows or Mac computer
- Nothing to install and no account to sign up for
- Your information stays **on your own computer**, never on the internet

---

## Important: this is not a professional tax tool

My Studio Ledger is a **record-keeping and planning aid**. The tax numbers it shows (the Quarterly Taxes page, the tax set-aside page and the Profit & Loss report) are **rough estimates only**. They use simple flat percentages and don't know your personal situation, deductions, credits, or the tax rules in your country or state, which change from year to year.

**Please don't rely on these figures alone.** Before you file a return or make a tax payment, **check your numbers and what you actually owe and when with a qualified tax professional** (an accountant or tax preparer) or your official tax authority. The program's authors aren't responsible for tax decisions made from it.

---

## Contents

1. [What you need](#1-what-you-need)
2. [Download and set up (step by step)](#2-download-and-set-up-step-by-step)
3. [How your information is saved (please read this)](#3-how-your-information-is-saved-please-read-this)
4. [A quick tour of each page](#4-a-quick-tour-of-each-page)
5. [Backups](#5-backups)
6. [Common questions and fixes](#6-common-questions-and-fixes)

---

## 1. What you need

- A computer (Windows or Mac)
- The **Google Chrome** or **Microsoft Edge** web browser. Both are free. Other browsers can open the app, but they can't save to a file, so use Chrome or Edge.

---

## 2. Download and set up (step by step)

### Step 1: Download the file

1. On this GitHub page, click the file named **`mystudioledger.html`** (or `index.html`) in the list of files.
2. Look for the **download button** (a small arrow pointing down, usually near the top right of the file view) and click it. If you see **"Download raw file"**, choose that.
3. Your browser saves the file in your **Downloads** folder.

> Tip: if you see a lot of code on the screen instead of a download, don't copy it. Use the download button instead.

### Step 2: Rename the file (only if needed)

If the file is called `index.html`, rename it so it's easy to find:

1. Open your **Downloads** folder.
2. Right-click the file and choose **Rename** (on a Mac: right-click, then **Rename**).
3. Type **`mystudioledger.html`** and press Enter.
4. If your computer asks whether you're sure about changing the file ending, choose **Yes** (Mac: **Use .html**).

### Step 3: Move it to your Documents folder

1. Create a new folder inside **Documents** called **My Studio Ledger**. (Right-click an empty space, then **New** and **Folder**.)
2. Drag `mystudioledger.html` from Downloads into that new folder.

You now have a tidy home for the program and, soon, your information.

### Step 4: Open the program

1. Open the **My Studio Ledger** folder and **double-click** `mystudioledger.html`.
2. If it opens in the wrong browser, right-click the file, choose **Open with**, and pick **Chrome** or **Edge**.
3. A yellow banner appears at the top: **"Keep your data in a file."**

### Step 5: Create your data file

1. Click **Create data file…** in the yellow banner.
2. A box opens to save a file. Choose the same **My Studio Ledger** folder inside Documents.
3. Leave the name as **`Painting-Data.json`** (or type a name you like) and click **Save**.
4. Your browser may ask permission to edit the file. Click **Allow** (see the next section).

That's it. The banner goes away, and the bottom of the left-hand menu shows **Saved to Painting-Data.json** with a green dot.

---

## 3. How your information is saved (please read this)

Your paintings, prices, sales, expenses and settings are saved in one small file called **`Painting-Data.json`** (the `.json` ending is just a type of text file the program uses). Don't worry about the odd name.

You will end up with **two files**:

| File | What it is |
| --- | --- |
| `mystudioledger.html` | **The program.** Double-click it to open. It holds none of your information. |
| `Painting-Data.json` | **Your information.** Every change you make is saved here automatically. |

**Keep both files together in the same folder** (for example, `Documents / My Studio Ledger`). That way you always know where everything is, and it's easy to back up.

Things to remember:

- **Don't rename, move or delete the `.json` file** while you use the program. If you do, the program won't be able to find your information. (If that happens, see [Common questions](#6-common-questions-and-fixes).)
- **Don't open the `.json` file and edit it by hand.** Make all changes inside the program.
- **Photos are stored inside the `.json` file**, so it grows as you add paintings. That's normal.
- **You'll see an "Allow" message each time you open the program.** Your browser asks, "Allow this site to edit the file?" This is a safety feature of the browser. Click **Allow** (or click anywhere on the page and then choose Allow). It doesn't mean anything is wrong.
- **Use one computer at a time.** If you keep the folder in a cloud service (OneDrive, iCloud, Dropbox), you can open it on different computers, but only **one at a time**. Wait until the cloud finishes syncing before opening it somewhere else.
- **Each person gets their own file.** If you share the program with another artist, they create their own data file. They can't see your information.

---

## 4. A quick tour of each page

The menu is on the left side of the screen. (On a small screen it becomes a row of tabs across the top.)

### Home

Your starting page, a quick look at how things are going.

- **Greeting and "Needs your attention":** Lists paintings that have been unsold for a long time (with **Edit price** and **Snooze** buttons), estimated tax payments coming due in the next 30 days that you haven't marked paid (with a **Mark paid** button; US region only), and any **Deadline** events from your calendar due in the next 30 days. Turning off **Use alerts** in Admin hides all of these.
- **Quick buttons:** **Add a painting**, **Mark a painting sold** and **Add an expense**.
- **Calendar:** Today is circled. A small orange dot marks a day you made a sale. A gold ring marks a date a tax payment is due. Use the **‹ ›** arrows to change months. Click **+ Event** (or click any day) to add an **art show**, a **deadline** or another event, with an optional end date for shows that last several days. Events are marked with a green dot (shows) or a red dot (deadlines) and are listed under the calendar, where you can click **Edit** to change or delete them.
- **Recent sales:** Your last few sales. Click **View** to see that year's sales.
- **Insights:** Paintings sold this year, total sales this year, paintings still available, and a countdown to your next event.

*Nothing to adjust here. It fills in from the other pages.*

### Paintings

Your list of artwork.

- **Add a painting:** Click **Add painting**. You can enter the title, the **date created** (pick it from a calendar), inventory number, height, width (and inches or centimeters), description, price, location and up to **3 photos**. Only the title is really needed. The rest is optional.
- **Sold count:** The **Sold in (year)** box counts paintings sold this calendar year. Hover over it to see last year's count and the all-time total.
- **Not for sale:** Tick **Not for sale** next to the price for paintings you've gifted or are keeping. The price box disappears and the painting is listed as **Not for sale**. This makes the program a catalog of all your work, not just what's for sale. These paintings don't count as Available, don't add to Inventory potential, never trigger age alerts, and don't appear in the Mark sold list. Use the **Not for sale** filter to see them. If you change your mind, edit the painting, untick the box and enter a price.
- **Inventory numbers:** When you pick the date created, the inventory number fills in automatically from that date as **DDMMYY** (for example, March 7, 2025 becomes `070325`). If two paintings share a date, the second becomes `070325-2`, and so on. You can type over the number with your own system at any time, and the app won't change it after that.
- **Search and filters:** Type in the search box to find a painting by title, inventory number, description, location or the year it was created. Use the menus to show only available or sold work, to pick a location, or to change the sort order.
- **Tiles or Table:** Switch between a picture grid and a simple list.
- **Edit or delete:** Use the buttons on each painting.
- **Mark sold:** Click **Mark sold** on a painting. A box asks **where it was sold** (for example, your studio or a gallery), the price, the date and the buyer. The commission is filled in automatically based on the location, and you can change it. You can also enter other fees. The sale then moves to your sales records.
- **Made a mistake?** Use **Undo sale** to put a painting back on the available list.

### Sales & Expenses

Your yearly money records.

- **Year menu (top right):** Choose which year to look at.
- **Summary boxes:** Sales, fees/commissions, expenses and net profit for the year.
- **Sales table:** Every sold painting for that year.
- **Expenses:** Add things you bought for your art business (paint, canvas, frames, shipping, studio costs, subscriptions). Type the date, a description, pick a **category** and enter the amount. You can change a category later or remove an expense.
- **Generate P&L:** Makes a Profit & Loss sheet for filing taxes. You can print it, save it as a PDF, or download it as a spreadsheet. It includes a box for your business name.
- **Download spreadsheet / CSV:** Gets your numbers into Excel or another spreadsheet program.
- **Archives menu:** Each new year, the previous year's records are saved automatically as a locked copy. Use this menu to look back at old years. Archived years are **view only**, but you can still print the P&L from them. Leave the archive (or click another page) to return to the current year.

### Quarterly Taxes

A rough guide to the tax payments the IRS expects during the year. *(If you chose the **Other** region in Admin, this page becomes the simpler **Tax Set-Aside** page. See Admin below.)*

- **Estimate settings:** Three boxes for the **self-employment tax rate**, **federal income tax rate** and **state income tax rate**. Change them to match your situation and the estimates update at once.
- **Quarterly breakdown:** Shows each quarter's sales, fees, expenses, net profit, the due date and the estimated payment.
- **The ▸ arrow** next to a payment opens a split between federal and state tax.
- **Paid:** Tick the box when you've made a payment. Today's date fills in, and you can change it to the day you actually paid. The bottom row shows how many payments are done.
- **Please note:** These are rough estimates, not tax advice, and a reminder to that effect is shown at the top of the page. Click **I understand, hide until next year** to hide the reminder; it comes back after January 1. Check the figures with a tax professional or IRS Form 1040-ES.

### Stats

Charts that show how your sales and work have gone over the years, so you can plan ahead. Use **Paintings sold / Sales $** at the top to switch the charts between counts and dollars, and the **Year** menu to focus the month charts on one year. Hover over any bar or dot to see its exact number.

- **Seasonal sales:** One line per year, month by month, plus a dashed average of past years. Months where the lines rise together are your busy season.
- **Sales by month and location:** Stacked bars showing which location sold the work in each month.
- **Inventory outlook:** Compares the paintings you have available with how many usually sell in the next three months, and says whether you're comfortable, tight or running low. It also points out the busiest month coming up.
- **Paintings created:** By year, and by month (both come from the **Date created** on each painting).
- **Sales and expenses by quarter:** Side by side, using the same tax quarters as the Quarterly Taxes page.
- **Extras:** Average sale price by year, how long paintings take to sell, sales by size, and sales by price range.

*Tip: to see your history here, enter older paintings and use **Mark sold** with the real date sold. Add older expenses with their real dates. The more years you add, the better the seasonal charts get.*

### Admin

Settings and housekeeping. It has five parts:

- **Alerts:** Tick or untick **Use alerts** at the top to turn alerts on or off. When they're off, the reminders on Home and the red number beside Admin disappear, and your settings are kept. When on, choose how many days an unsold painting can sit before it appears on your Home page (the default is 180). Choose how long **Snooze** hides it. Here you can also see snoozed paintings and clear all snoozes. The idea is to remind you when it may be time to lower a price, run a sale or try a new location. A small red number beside **Admin** in the menu shows how many alerts are waiting.
- **Locations:** The places you sell or store work. **Studio** (0% commission) is already there. To add a gallery, click **+ Add location**, give it a name and a **commission percentage** (required). Contact name, email and phone are optional. You can edit or remove locations later.
- **Region & Tax:** Choose your **region** and **currency**.
  - **United States** is the default, with US federal, state and self-employment estimates and IRS quarterly dates.
  - **Other** is for anywhere else. Pick your currency (pounds, euros and others), and type the **percent of profit to set aside for taxes** that your accountant or tax authority suggests. The Quarterly Taxes page then turns into **Tax Set-Aside**: it shows each quarter's profit and the suggested amount to put aside, with a tick box and date for when you've done it. It doesn't show due dates or know any country's tax rules, and the Profit & Loss report leaves out the US tax-form line numbers.
  - A reminder that these are rough estimates is shown on this page too.
- **Style:** Choose your own colors for the **header bar**, **buttons and highlights**, **text** and **alerts**. Click a colored square to pick a color, and you'll see the change straight away. Or try a **Quick look** (Forest, Plum, Terracotta, Slate). Text on the header and buttons switches between white and black by itself so it stays readable. Custom text color applies in light mode (dark mode keeps its own light text). Each color has a **Reset** button, and **Reset all to default** puts everything back. Your colors are saved with your data file.
- **Backup & Restore:** Shows which data file you're using, lets you create a new one or open an existing one, and has the backup and restore buttons (see below).

---

## 5. Backups

A backup is a spare copy of your information, in case a file is lost or your computer breaks.

1. Go to **Admin**, then **Backup & Restore**.
2. Click **Download full backup (.json)**.
3. The backup goes to your **Downloads** folder. **Move it somewhere safe**: a USB stick, or a cloud folder like OneDrive, iCloud or Google Drive.

The program reminds you about once a week. To bring a backup back, use **Restore from backup…** on the same page and choose the file. Restoring **replaces everything** currently in the program, so the program asks you to confirm first.

---

## 6. Common questions and fixes

**The program shows "Reconnect your data file."**
Click anywhere on the page, then choose **Allow** when the browser asks. If the file was moved or renamed, click **Open a different file…** and pick your `Painting-Data.json` file.

**I opened the program and my paintings are gone.**
Don't panic. Go to **Admin**, **Backup & Restore**, click **Open existing file…** and choose your `Painting-Data.json`. If you can't find it, search your computer for `Painting-Data.json`, or use your latest backup.

**I created a new data file but it brought my old information with it.**
When you create a file and the program already has information, it asks whether to **Start empty** or **Copy current data**. Choose **Start empty** for a fresh start. Your older file isn't changed.

**It says "Browser storage only" or won't save to a file.**
You're probably not using Chrome or Edge, or the page is open inside another app. Download the program and open it directly in Chrome or Edge.

**Can I use it on my phone?**
It's designed for a computer. The page will display on a phone, but saving to a data file works best in Chrome or Edge on a computer.

**Is my information private?**
Yes. Everything stays in the file on your computer. Nothing is sent anywhere. (The program loads fonts, and the Excel download tool, from the internet when you're online. These don't include your information.)

**Can I use it on two computers?**
Yes, if the folder is in a cloud service, but use only one computer at a time and let the sync finish first.

---

*Made for artists. Free to use and share.*

If this program helps you, you can [support it with a tip here](https://www.paypal.com/ncp/payment/JPDWDGR6YEYKS). It's completely optional, and the app works exactly the same either way.
