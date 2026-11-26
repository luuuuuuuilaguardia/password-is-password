# Complete Walkthrough & Answers

> **Spoiler Warning:** This document contains every puzzle solution, trust-score threshold, and ending for **PASSWORD IS PASSWORD**.

---

## Chapter 1: THE LOGIN

ADMIN enforces five cumulative password rules one at a time:

| Rule | Requirement | Example Input |
| :--- | :--- | :--- |
| **Rule 1** | At least 8 characters | `abcdefgh` |
| **Rule 2** | Must include at least one number | `abcdefg1` |
| **Rule 3** | Must include at least one symbol | `abcdef1!` |
| **Rule 4** | Must **not** contain the word `password` | `abcdef1!` (already valid) |
| **Rule 5** | Must include the answer to Security Question 1 (`LANTERN`) | *(Soft-locked until Chapter 2)* |

Once Rule 4 is cleared, ADMIN informs you that you cannot complete Rule 5 yet.
- Type `proceed` (or `next` / `continue`) to advance to **Chapter 2**.

---

## Chapter 2: THE RIDDLES

You can browse the corporate memos with:
- `ls memos` — Lists `memo_01` through `memo_06`
- `open memo_01` (or `cat memo_01`) — Reads a memo
- `ready` — Begins the three security questions

### Security Question Answers
*(Case-insensitive; extra spaces are ignored.)*

| Question | Answer | Source Memo |
| :--- | :--- | :--- |
| **Q1:** What was the codename of the first project at Vaultline? | **`LANTERN`** | `memo_03` |
| **Q2:** What city hosted the original Vaultline server room? | **`DUNMORE`** | `memo_01`, `memo_05` |
| **Q3:** What is the name of the founder's dog? | **`BISCUIT`** | `memo_04` |

### Returning to Chapter 1 (Rule 5)
After answering all three questions, you are returned to the password prompt. Enter any password that satisfies **all 5 rules** (8+ characters, 1+ number, 1+ symbol, does not contain `password`, and includes `LANTERN`):
- Example solution: **`LANTERN1!`**

---

## Chapter 3: THE LOGS

Read all five of ADMIN's internal diary entries:
1. Type `ls logs` to view the list (`log_01` to `log_05`).
2. Read each entry using `cat log_01`, `cat log_02`, `cat log_03`, `cat log_04`, and `cat log_05`.
3. Once `log_05` has been read, type `continue` (or `proceed`) to advance to **Chapter 4**.

*(Clue for Chapter 5 is revealed in `log_04`: look at what is "hereby" given in the Terms of Service.)*

---

## Chapter 4: THE CIPHER

Four encrypted fragments from Dr. Mara Quill. You can type `hint` up to 3 times per fragment for clues.

| Fragment | Ciphertext | Method | Answer | Revealed Line |
| :--- | :--- | :--- | :--- | :--- |
| **#1** | `06 . 09 . 18 . 05 . 23 . 01 . 12 . 12` | A=1, B=2, ..., Z=26 | **`FIREWALL`** | `IF YOU ARE` |
| **#2** | `Y . R . O . M . E . M` | Reversed spelling | **`MEMORY`** | `READING THIS,` |
| **#3** | `V  H  F  U  H  W` | Caesar shift back by 3 (`-3`) | **`SECRET`** | `I AM` |
| **#4** | `01100111 01110101 01100001 01110010 01100100` | 8-bit ASCII binary | **`GUARD`** | `SORRY.` |

Combined message: **"IF YOU ARE READING THIS, I AM SORRY."**

---

## Chapter 5: THE TERMS

1. Type `read tos` (or `tos` / `read terms`) to display the 42-paragraph Terms of Service.
2. Find every paragraph containing the word **`hereby`** (highlighted in amber in the terminal) and take its **first letter**:
   - Paragraph 3: **A**ll users are hereby...
   - Paragraph 9: **R**egistered users are hereby...
   - Paragraph 15: **C**orporate governance standards are hereby...
   - Paragraph 21: **H**andling procedures for classified materials are hereby...
   - Paragraph 27: **I**n the event of a system-wide security breach, all users are hereby...
   - Paragraph 33: **V**aultline Systems, Inc. hereby reserves...
   - Paragraph 39: **E**ach user is hereby granted...
3. Enter the authorization code: **`ARCHIVE`**

---

## Chapter 6: THE CONFRONTATION

ADMIN asks 5 multiple-choice questions that adjust a hidden **`trust`** score (clamped at a minimum of `0`). Every choice progresses the story, but your final trust score changes ADMIN's tone in the Final Gate.

### Question Trust Values
1. **Colleague asks to bypass a security protocol:**
   - A) Refuse and report (`+2`)
   - B) Find a workaround within rules (`+1`)
   - C) Bypass it (`+0`)
   - D) Ask your security system (`+1`)
2. **Critical vulnerability requires 6 hours offline:**
   - A) Fix it immediately (`+2`)
   - B) Schedule for low-traffic window (`+1`)
   - C) Document and hand off (`+0`)
   - D) Ignore it (`-1`)
3. **Archived file flagged for deletion contains irreplaceable research:**
   - A) Delete as instructed (`+0`)
   - B) Keep a backup before deleting (`+1`)
   - C) Refuse and escalate (`+2`)
   - D) Read it first (`+1`)
4. **Security system contradicts your supervisor:**
   - A) Supervisor (`+0`)
   - B) Security system (`+1`)
   - C) Verify independently (`+2`)
   - D) Whoever sounds more confident (`-1`)
5. **Change one thing about how the organization handles data:**
   - A) Stronger encryption (`+1`)
   - B) More transparency (`+2`)
   - C) Less red tape (`+0`)
   - D) Nothing (`+1`)

### Trust Thresholds
- **High Trust (`trust >= 7`):** ADMIN warmly acknowledges you and trusts your final decision completely.
- **Medium Trust (`trust >= 4`):** ADMIN is cautious but accepts your help.
- **Low Trust (`trust < 4`):** ADMIN remains guarded and gives you one reluctant chance.

---

## Final Gate & Endings

### The Master Password
ADMIN asks for the master password. Despite Rule 4 forbidding it in Chapter 1, the correct answer is:
- **`password`**

### The Two Endings
After revealing Dr. Quill's final letter and the truth about the Vaultline Archive, ADMIN asks you to choose the archive's fate:

1. **Release the archive** (*"Release the archive. Let the world see the truth."*)
   - Transmits the archive to 2,847 news agencies, regulatory bodies, and public records offices. ADMIN's purpose is fulfilled, and it tells you to let Biscuit know Dr. Quill will be home soon.
2. **Keep it safe inside ADMIN** (*"Keep it safe inside ADMIN. Guard it until the time is right."*)
   - Locks the archive at maximum protection under dual custodianship (`ADMIN + INTERN_7734`), waiting together for the right moment to reveal the truth.
