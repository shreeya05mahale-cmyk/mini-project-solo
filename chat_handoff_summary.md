# Handoff summary: University Asset Inventory & Procurement Management System

Paste this at the start of a new chat so Claude can continue where we left off.

## How I want to work
- I'm a beginner in web development. I know C and Java.
- Act as my mentor: explain concepts simply with small examples (not my project code), let me write the code myself, review what I paste, give hints before answers, and explain errors.
- I'm learning in a personal repo (`infocell-learning`). A separate team repo holds the sprint documents. The full project is being built separately in Antigravity from a detailed prompt, and I review that code with you.

## Project
- Web system for KLE Tech's InfoCell department that replaces manual IT-asset procurement: request → approvals → quotations → purchase order → goods receipt → inventory.
- Approval chain (provisional, kept in a config file): HOD submits (auto-approved) → **Coordinator always approves** → Registrar if ₹10,000 or more → VC if ₹50,000 or more → PC if ₹2,00,000 or more.
- Must also import the university's **existing assets** from a CSV file.
- Out of scope: complaints, repairs and maintenance, digital signatures, payments, auto-approval by unread email.
- Four engines: E1 Workflow, E2 Ledger, E3 Concurrency, E4 Web & Communication.
- Roles: ADMIN, HOD, COORDINATOR, REGISTRAR, VC, PC, STORE.

## Tech stack
- Frontend: plain HTML + CSS + vanilla JavaScript (no React)
- Backend: Node.js + Express (REST API)
- Database: PostgreSQL via `pg`, plain parameterised SQL
- Login: express-session + connect-pg-simple + bcrypt
- Secrets in `.env` (gitignored)

## Design work done
- **ER diagram (Chen notation):** 11 entities; weak entities Request items and Approvals (partial keys item_id and approval_id); total participation shown with double lines; derived attribute total_amount; 16 relationships, including "received as" (Request items → Goods receipts). "decides" is a single line on the Approvals side, because pending approvals have no decider yet.
- **Schema:** composite PKs for request_items and approvals; goods_receipts links to (request_id, item_id) instead of storing an item name; approver_id is nullable until decided.
- **Normalization:** 3NF, with deliberate stored derived values (purchase_requests.total_amount, assets.quantity, purchase_orders.total_amount, approvals.approver_role).
- Files to keep: er_diagram_chen.pdf, schema_diagram.pdf, antigravity_prompt.md.
- Not yet redrawn: the API / data exchange flowchart (neutral style). Its known issues: boxes with no incoming arrow ("Check request details", "Check/retrieve records"), and engine names that differ from the brief.

## UI style
Inspired by pennylane.ai: white background, text #232323, blue accent #0074E0 (hover #005FB7), border #CFCFCF, surface #F8F9FA, Quicksand headings and Roboto body text, small 5px radius, plus pastels for decoration and status badges (blue #BFE3F7, pink #FBE5F0, yellow #FBE7B2, lavender #E3D4F5). Never use pastels for text, and always put dark text on them.

## My learning progress
1. Setup done: VS Code, Node, PostgreSQL + pgAdmin, Git, Live Server; personal GitHub repo with a Node .gitignore.
2. `public/index.html` plus `public/css/style.css`: learned headings, paragraphs, lists, block vs inline elements, CSS selectors, variables, padding/margin shorthand, inheritance, max-width centring, DevTools.
3. `public/login.html` built: form, labels, email/password inputs, flexbox centring with a class on `<body>`, overriding the shared body rule (specificity), box-sizing, attribute selectors, :focus with a transition, min-height vs height.
4. Noticed that the form sends the password in the URL (GET). This gets fixed with JavaScript + POST.

## Next step
First JavaScript lesson: stop the form's default submission (`preventDefault`), read and validate the inputs, show error messages. Then build an Express server, then connect to PostgreSQL.
