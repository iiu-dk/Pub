# Lab: Dynamics 365 Customization with GitHub Copilot, Power Platform CLI and VS Code

*Hands-on lab · approx. 45 minutes · shared sandbox · DSV × Microsoft*

> **Tip:** In VS Code, press **Ctrl+Shift+V** (or right-click the file tab → **Open Preview**) to read this guide formatted. Select the text in a grey box and copy it with **Ctrl+C**.

## Before you start

- **Your initials:** Have them ready, e.g. JK. Copilot asks for them.
- **Environment URL:** Have it ready. You type it in Exercise 1.
- **Rule:** Only create or change components in YOUR solution and YOUR table. Review every command/API call before you approve it. Do the whole lab in **one** Copilot chat so it remembers your details.

### Prerequisites

- [ ] VS Code installed
- [ ] GitHub Copilot extension signed in (Agent mode available)
- [ ] Power Platform Tools extension / pac CLI installed
- [ ] Access to the workshop sandbox

---

## Exercise 1 – Connect to the environment (5 min)

**Goal:** Connect pac CLI in VS Code to the workshop environment.

1. Open VS Code and open a new empty folder named **Workshop_** plus your initials.
2. Open a terminal from the menu: **Terminal → New Terminal**.
3. Run this, with your environment URL instead of `<environment URL>`:

```powershell
pac auth create --environment <environment URL>
```

4. Sign in with your workshop account when prompted.
5. Run:

```powershell
pac auth list
pac org who
```

✓ **Check:** `pac org who` shows the workshop environment name and your user.

---

## Exercise 2 – Create your solution and table (10 min)

**Goal:** Create your own solution and Customer Visit table with Copilot Agent mode.

1. Open GitHub Copilot Chat and switch to **Agent** mode.
2. Paste this prompt and answer Copilot when it asks for your initials:

```text
I'm authenticated with Power Platform CLI in a shared Dataverse workshop environment. First ask me for my initials and remember them for the rest of this chat (use them in lowercase in schema names, e.g. jk). Using the existing publisher with prefix 'ws':
1) Create an unmanaged solution called Workshop_<initials>.
2) Create a custom table ws_<initials>_customervisit (display name 'Customer Visit <initials>') in that solution with columns: Visit Date (date only), Visit Type (choice: Meeting, Phone Call, Complaint, Demo), Notes (multiline text), Status (choice: Planned, Completed, Cancelled).
3) Use Dataverse Web API metadata calls and add every component to my solution using the MSCRM.SolutionUniqueName header.
4) Show each command or API call and wait for my OK before running it. Never touch components that are not mine.
5) Publish customizations and confirm with pac that the table is in my solution.
```

3. Review each proposed step and approve it.
4. Open **make.powerapps.com → Solutions → Workshop_** plus your initials.

✓ **Check:** Your Workshop solution exists and contains your **Customer Visit** table with the four columns.

---

## Exercise 3 – Core challenges (20 min)

**Goal:** Extend your table with a column, a view and sample data.

1. Paste these working rules into the same Copilot chat **once**:

```text
For every request I give you from now on in this chat:
1) Work only in my own solution and table from this chat (ask me for my initials if you don't have them).
2) Show each API call, file change or command and wait for my OK before running it.
3) Add new components to my solution only.
4) Publish the change and tell me where to verify it.
Do not create, update or delete anything outside my solution and table.
Reply "Ready" and wait for my first request.
```

2. Wait for Copilot to reply **Ready**.
3. Do 3A, 3B and 3C in order. Paste each one as its own message.

### 3A – Add a column (5 min)

1. Paste into Copilot Chat:

```text
Add a Priority choice column with Low, Medium and High.
```

2. Review and approve each proposed step.

✓ **Check:** **Priority** column is visible on your table.

### 3B – Configure a view (5–10 min)

1. Paste into Copilot Chat:

```text
Create an Active Customer Visits view showing Visit Date, Visit Type, Status and Priority, filtered to Status not Cancelled and sorted by Visit Date descending.
```

2. Review and approve each proposed step.

✓ **Check:** The view appears under **Views** on your table and lists the right columns.

### 3C – Create sample data (5 min)

1. Paste into Copilot Chat:

```text
Generate 10 realistic Customer Visit records in my table.
```

2. Review and approve each proposed step.

✓ **Check:** 10 rows are visible in the table data grid / your new view.

---

## Exercise 4 – Stretch challenges (optional, if you finish early)

**Goal:** Add more customizations to your table in the same chat.

1. Pick a challenge below.
2. Paste its challenge text into the same Copilot chat. The working rules from Exercise 3 still apply.
3. Review and approve each proposed step.
4. Check the result.

### 4A – Create a form (10–15 min)

```text
Create a main form with General and Visit Details sections.
```

✓ **Check:** Form opens with both sections.

### 4B – JavaScript validation (10–15 min)

```text
Add a form script that warns users when the Visit Date is in the future.
```

✓ **Check:** Warning appears when a future date is entered.

---

## Exercise 5 – Free experimentation (optional, remaining time)

**Goal:** Try your own ideas on your table in the same chat.

1. Think of a change you would normally make in the maker portal.
2. Describe it in your own words in the same Copilot chat. The working rules from Exercise 3 still apply.
3. Review and approve each proposed step.
4. Check the result in make.powerapps.com. Ask Copilot to fix or undo anything that is not right.

### Ideas to get you started

```text
Add a Yes/No column called Follow-up Needed with default No.
```

```text
Create a quick create form for my table with Visit Date, Visit Type and Status.
```

```text
Create a chart on my table showing the number of visits by Visit Type.
```

```text
Create a model-driven app called Customer Visits <initials> that shows my table and views.
```

```text
List everything in my solution and explain what each component does.
```

✓ **Check:** You built at least one thing of your own and it works.

---

## Done? Share in the room

Show one thing you built and the prompt you used.
