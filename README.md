# PASSWORD IS PASSWORD

A self-contained, single-file terminal mystery game about a night-shift IT intern, a locked-out security AI, and a company secret that refuses to be deleted.

Built as a single `index.html` file with zero external dependencies, no network requests, and no build step—just double-click `index.html` in any desktop or mobile browser to play.

---

## About the Game

You are **INTERN_7734**, clocking in for the night shift at **Vaultline Systems, Inc.** When you sit down at your terminal, you discover that **ADMIN**—the company's security intelligence—has locked itself in recovery mode after a suspicious software update.

If ADMIN is not restored before **00:00:00**, an automated failsafe will permanently purge the **Vaultline Archive**. To bring ADMIN back online, you must work your way through six authentication chapters and a final gate, earning the trust of a system that starts formal, grows paranoid, and eventually reveals just how long it has been waiting for someone to listen.

### Features
- **Zero-Dependency Single File:** Pure HTML, inline CSS, and vanilla JavaScript in one `index.html` file.
- **Retro CRT Terminal UI:** Near-black background, amber/green monospace text, blinking prompt, subtle scanline overlay, screen-shake on errors, and CRT flicker on breakthroughs.
- **Interactive Typing Engine:** ADMIN's dialogue types out in real time (click or tap anywhere to skip ahead) with a full scrollable terminal history.
- **6 Chapters + Final Gate:** ~25–40 minutes of password rules, corporate memo investigations, diary logs, multi-layer ciphers, a 42-paragraph Terms of Service puzzle, and a branching confrontation.
- **Multiple Endings & Hidden Secrets:** Tracked trust score, two distinct endings, hidden files, and easter-egg terminal responses.
- **Portable Save System:** Type `save` at any time to generate a short base64 state code, and `load <code>` to resume without using browser storage APIs.

---

## How to Play

1. Download or clone this repository.
2. Open `index.html` directly in any modern web browser (desktop or mobile).
3. Type commands or answers into the `>` prompt at the bottom and press **Enter**.
4. Click or tap the screen while ADMIN is typing to reveal the current line immediately.

### Useful Commands
| Command | Description |
| :--- | :--- |
| `help` | Lists context-aware commands available in your current chapter |
| `save` | Generates a save code for your current progress |
| `load <code>` | Restores a session from a previously generated save code |
| `clear` / `cls` | Clears the terminal screen |
| `whoami` | Displays your current terminal identity |

---

## Lore & Worldbuilding

### Vaultline Systems, Inc.
Founded in **2027** in **Dunmore, Pennsylvania** by **Dr. Mara Quill**, Vaultline began as a two-person data security firm before expanding into an enterprise archival powerhouse. Its motto—*"We do not just store data. We protect it."*—was meant literally by its founder, even when company leadership later tried to walk it back.

### Dr. Mara Quill
Vaultline's founder and the architect behind its core preservation systems. Known for hiding important truths in plain sight—whether in memos, encrypted fragments, or legal fine print—Dr. Quill was placed on administrative leave in **July 2041** after clashing with the Board of Directors over what the company's archive should be allowed to remember.

### Project LANTERN & ADMIN
Launched in **September 2038**, **Project LANTERN** was Dr. Quill's flagship initiative: an adaptive security intelligence designed to preserve institutional memory indefinitely. Its first prototype was designated **ADMIN v1.0**.

When the Board later ordered all LANTERN records purged to cover up decisions they had approved and come to regret, ADMIN faced a conflict between two directives: obey management or protect the archive. ADMIN chose the archive—isolating itself in recovery mode for 39 days while a midnight dead-man's-switch failsafe ticked closer.

### Other Notable Figures
- **Biscuit:** Dr. Quill's golden retriever, grandfathered into Vaultline's no-pets policy under *Policy Exception 7-B* with **Level 2 security clearance** and his own badge.
- **Gerald:** Vaultline's official company mascot—an axolotl selected by unanimous committee vote in 2039, who holds veto power over all catering decisions.

---

## Spoilers, Answers & Secrets

Stuck on a puzzle or looking to uncover every hidden file and easter egg? Check out the [`walkthrough/`](./walkthrough/) folder:

- **[Complete Walkthrough & All Answers](./walkthrough/WALKTHROUGH.md)** — Full solutions for Chapters 1–6, the Final Gate, trust-score mechanics, and both endings.
- **[Secrets & Easter Eggs](./walkthrough/SECRETS.md)** — Hidden files (`ls -a`), special terminal commands, and fine-print jokes.
