# PROMPTS.md

## Task 1: Fix Delete Button in Fresher Hub

### 1. Vague Prompt

"My delete button is not working, fix it."

### 2. Rewritten Prompt

**Goal:** Fix the Delete button in the Fresher Hub notice board.

**Context:** In `notices.js`, the DELETE API returns status 200 and deletes the notice from `db.json`, but the notice still appears on the screen until refresh.

**Constraints:**
- Use plain JavaScript and fetch.
- Do not install new packages.
- Do not change HTML structure or `db.json` shape.

**Output:** Explain the cause in 2-3 lines and show only the changed function.

**Done When:** The deleted notice disappears immediately without refreshing, and other notices remain visible.

### 3. What Changed?

The vague prompt does not explain the actual problem. The rewritten prompt provides the file name, API behaviour and expected result. This helps AI give a solution closer to my existing project.

---

## Task 2: Create a Login Page

### 1. Vague Prompt

"Make a login page."

### 2. Rewritten Prompt

**Goal:** Create a responsive login page.

**Context:** My project uses HTML, CSS and vanilla JavaScript. It already has a navigation bar and footer.

**Constraints:**
- Do not use React or other frameworks.
- Do not install packages.
- Reuse existing CSS.
- Add form validation.
- Do not store passwords in localStorage.
- Do not create fake authentication.

**Output:** First explain the implementation plan, then provide the required code.

**Done When:** The login page works on mobile and desktop, validates inputs and follows the existing design.

### 3. What Changed?

The rewritten prompt explains the technologies, design and security requirements. The answer becomes more useful and easier to implement in my project.

---

## Task 3: Gym Management Database Report

### 1. Vague Prompt

"Write SQL for the report."

### 2. Rewritten Prompt

**Goal:** Write an SQL report showing the most popular gym classes based on bookings.

**Context:** My Mini Project 3 database contains `members`, `trainers`, `memberships`, `classes`, `payments` and `bookings`.

Important columns:
- `classes`: class_id, class_name, trainer_id, class_time, max_capacity, status
- `bookings`: booking_id, member_id, class_id, booking_date, status

**Constraints:**
- Use MySQL 8.
- Use existing table and column names.
- Count actual bookings, not class capacity.
- Include classes with zero bookings.
- Do not count cancelled bookings.
- Avoid duplicate counting.

**Output:** Provide the SQL query and explain it in simple words.

**Done When:** Show each class with its booking count, including classes with zero bookings, sorted from highest to lowest.

### 3. What Changed?

The rewritten prompt provides actual table names, columns and report requirements. It reduces incorrect SQL and helps AI generate a query that matches my database.

---

## Final Learning

I learned that a good prompt has five important parts:

1. **Goal** – What do I want to achieve?
2. **Context** – What information does AI need?
3. **Constraints** – What rules should AI follow?
4. **Output** – What answer do I expect?
5. **Done When** – How will I check the result?

A clear prompt helps AI understand my requirements and give better answers. I should always understand and test AI-generated code before using it.