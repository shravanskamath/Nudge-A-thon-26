# Nudge-A-Thon '26: Event Website + Certificate Verification

A standalone event website in the style of the Nudge-A-Thon poster. It's built for people who open it **after receiving a certificate** (participants, and employers or colleges checking a certificate). **Certificate verification comes first**, followed by a short record of the event: about, what participants did, mission, partners and contact.

---

## What's in this folder

> **Start with `HOW-TO-Add-Participants-Guide.pdf`.** It's an illustrated step-by-step version of this file, with before/after screenshots.

| Item | What it is |
|---|---|
| `upload-this-folder/` | **The website.** This whole folder is what goes online |
| `upload-this-folder/index.html` | The site |
| `upload-this-folder/participants.csv` | The register: **34 numbered slots** (24 registered + 10 spare for on-spot), all names blank for now |
| `upload-this-folder/photos/` | Passport photos go here |
| `demo.html` | Preview with sample names and placeholder photos. Double-click it to open in Chrome. **Don't upload** |
| `participants-example.csv` | A small filled-in example, showing a registered row, an on-spot row and an unused spare |
| `previews/` | Before/after screenshots on desktop and phone |
| `HOW-TO-Add-Participants-Guide.pdf` | Illustrated step-by-step guide |

---

## How the 34 slots work (24 registered + 10 spare)

`participants.csv` already contains certificate numbers **NAT26-0001 to NAT26-0034**:

| Numbers | Slot column says | Use for |
|---|---|---|
| NAT26-0001 to NAT26-0024 | `Registered` | The 24 people already registered |
| NAT26-0025 to NAT26-0034 | `On-spot spare` | Up to 10 on-spot registrations, given out in order |

- **A row only appears on the website once its Participant Name is filled in.** Empty slots stay hidden, so unused spares never show up as blank rows.
- If **every** name is blank, the site shows *"Final list will be published after the TRIBES Conference"*.
- Need more than 10 spares? Add rows `NAT26-0035`, `NAT26-0036`, and so on, at the bottom.
- If someone registered doesn't turn up, leave their name blank (or delete the row) and they won't appear.
- The `Slot` column is just for you in Excel. The website ignores it.

**Tip for certificate printing:** print certificates for all 34 numbers if you like. Only the ones you fill in on the register become "verifiable".

---

## Step 1: Put the site online (free, ~5 minutes) with Netlify

1. Go to **app.netlify.com** and sign up free (a Google or GitHub login works).
2. Open **app.netlify.com/drop**.
3. Drag the **`upload-this-folder`** folder onto the page. In about 10 seconds the site is live at a random address.
4. Rename it: **Site configuration → Change site name** → e.g. `nudgeathon26` gives **https://nudgeathon26.netlify.app**.
5. Open the link on your phone and check it.

> Stay logged in. Sites dropped without an account are deleted after about an hour.

## Step 2: Make the QR code

- Make it from the final link plus `#verify`, e.g. `https://nudgeathon26.netlify.app/#verify`, so a scan lands straight on verification.
- Use a **static** QR generator, download it as SVG or high-resolution PNG, scan it once to test, then send it to the certificate designers.
- **Don't rename the site after this.** Printed QRs depend on the link.

## Step 3: Fill in the register + photos (during/after the event)

Open `participants.csv` in Excel and fill each row:

| Column | What to type |
|---|---|
| Certificate No | Already filled. Don't change it |
| Participant Name | Full name as on the certificate |
| Institution | College / organisation |
| Team | Team name |
| Participation Status | `Participated`, `Winner`, `Runner-up` (winners get a gold badge) |
| Photo | Leave **blank** if the photo is named after the certificate number (recommended). Otherwise type the filename, e.g. `rohan.jpg` |
| Slot | Leave as is |

- **Never add** phone numbers, emails, roll numbers or addresses. The CSV file is public.
- Save: **File → Save As → CSV UTF-8 (Comma delimited)**, keeping the name `participants.csv`.

**Photos:**
- Name each one by certificate number: `NAT26-0001.jpg`, `NAT26-0025.jpg`, …, with **lowercase `.jpg`**.
- Passport crop, about 300 × 400 px, under 200 KB each (shrink phone photos).
- If a photo is missing, the site shows the person's initials instead.
- Get participants' OK for their photo to appear publicly (one line in the registration form is enough).

## Step 4: Update the live site

Put the updated `participants.csv` and photos into `upload-this-folder`, then in Netlify go to **your site → Deploys** and drag the folder onto the drop box. Done. The same QR now shows the register.

Repeat any time to add an on-spot person or fix a spelling mistake.

---

## Settings

Open `upload-this-folder/index.html` in Notepad. Near the bottom is the `CONFIG` block:

```js
eventName     : "Nudge-A-Thon '26",
eventDates    : "12 – 13 December 2026",
venue         : "IISc, Bengaluru",
issuedBy      : "CPDMED, DM, IISc Bengaluru",
issueDate     : "At TRIBES Conference",     // change to the real date once known
contactEmail  : "ayush.nudgethon2026@gmail.com",
finalListDate : "the TRIBES Conference",    // "Final list will be published after …"
partners      : [ ...partner names, shown in the moving strip... ]
```

All other text (about, journey, mission, contact numbers) is plain text in the same file and can be edited directly.

---

## What moves on the site

- The title letters rise in one by one, and the sun glows drift slowly with a slight parallax as you scroll.
- A yellow progress line runs along the top. The nav bar shrinks once you scroll and underlines the section you're in.
- Sections fade up into view, and the stats count up from 0.
- The ↗ arrow next to NUDGE draws itself in, then floats gently.
- Hover effects: buttons fill yellow and their arrow turns; journey cards lift; partner tags lift. Partners scroll in two moving strips.
- On the register, rows slide in, and tapping a photo opens it larger.
- People who have "reduce motion" turned on in their phone or computer settings get a still version automatically.

## Testing

- **`demo.html`:** double-click it. It opens the way the live site looks **now** ("will be published" message). Use the small dark pill at the bottom to switch to **"After upload: details"** and see how the register looks once the host uploads the filled list. Scroll the whole page, hover the buttons, open the menu at phone size, and try the search, filter and photo enlarge.
- **`upload-this-folder/index.html` opened from your computer** shows a note that the list is blocked. That's normal: browsers don't let local files read the CSV. It works once online.

## Common problems

| Problem | Fix |
|---|---|
| "Missing column(s) in CSV" | A heading was changed. Copy the headings from `participants-example.csv` |
| Odd characters in names | Re-save from Excel as **CSV UTF-8** |
| Initials instead of a photo | Filename mismatch. Check the certificate number, lowercase `.jpg`, and that it's inside `photos/` |
| Someone filled in but not showing | Their **Participant Name** cell is empty, or the new CSV wasn't re-uploaded to Netlify |
| Site gone after an hour | It was dropped without logging in. Log in and drop it again |
