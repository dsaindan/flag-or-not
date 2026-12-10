# Flag or Not? — phone mode setup (about 10 minutes)

The laptop is the big screen. Everyone scans a QR code and votes on their own phone.
Without step 1, the game still works in "Pass one screen" mode.

## 1. Make a free Firebase Realtime Database (this syncs the phones)
1. Go to https://console.firebase.google.com and click **Create a project**. Name it `flag-or-not`. You can turn Google Analytics off.
2. In the left menu: **Build → Realtime Database → Create database**.
3. Pick the United States location, then choose **Start in test mode**, then **Enable**.
   (Test mode stays open for 30 days. That covers the playtest and the Sunday submission.)
4. At the top of the Data tab you'll see a link like
   `https://flag-or-not-12345-default-rtdb.firebaseio.com`. Copy it.

## 2. Paste the link into config.js
Open `config.js` and paste it between the quotes:

    window.FON_CONFIG = { db: "https://flag-or-not-12345-default-rtdb.firebaseio.com" };

## 3. Put the folder online
**Vercel:** in Terminal, inside this folder, run `npx vercel --prod` and follow the prompts
(log in, accept the defaults). It prints your link, e.g. `https://flag-or-not.vercel.app`.
Or push the folder to GitHub and use Vercel's **Add New → Project → Import**.

No terminal? https://app.netlify.com/drop lets you drag this folder in and gives you a link.

## 4. Test before class (2 minutes)
1. Open your link on the laptop and click **Play with phones**.
2. Scan the QR code with two phones, join with nicknames, and press **Everyone's in. Start!**
3. Play one exhibit. If both phones vote and the big screen flips, you're set.

If something breaks during the playtest, go back to the title screen and choose **Pass one screen**.
