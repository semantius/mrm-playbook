---
name: mrm-playbook
description: >-
  Build a free Marketing Resource Management (MRM) module on Semantius. Also
  use for requests to build campaign planning, marketing budget or marketing
  calendar systems, in any wording. Typical entities: Campaigns, Deliverables,
  Projects, Budget Lines, Budgets, Proofs, Review Decisions, Work Requests,
  Departments, Assets, Asset Tags, Expenses, Vendors, Marketing Activities,
  Creative Briefs, Campaign Results, Metrics, Project Templates, Template
  Tasks, Marketing Plans. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# MRM Playbook

Build a Marketing Resource Management (MRM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Campaign planning. Plan every marketing campaign with its purpose, dates,
  owner, channels and status in one shared calendar. Entities: Campaigns.
  Enums: Campaign Type, Marketing Channel.
- Projects and deliverables. Run the work as projects and track every piece
  to be produced with owner, due date and status. Entities: Deliverables,
  Projects. Enums: Deliverable Type, Project Type.
- Budget planning. Set the marketing budget and divide it into lines by
  category and campaign. Entities: Budget Lines, Budgets. Enums: Expense
  Category.
- Review and approval. Send each version of a deliverable to reviewers and
  keep their decisions. Entities: Proofs, Review Decisions, Deliverables.

**Common:**

- Work requests. Take in requests for marketing work from other departments
  and accept, decline or schedule them. Entities: Work Requests, Departments.
  Enums: Request Type.
- Asset library. Keep approved images, videos and documents so that people
  find and reuse them. Entities: Assets, Asset Tags. Enums: Asset Type.
- Expense tracking. Record planned and actual expenses with vendors against
  the budget. Entities: Expenses, Budget Lines, Vendors. Enums: Expense
  Category.
- Marketing activities. Break a campaign into the emails, ads, posts and
  events it consists of, each with its own channel, dates and owner. Entities:
  Marketing Activities. Enums: Activity Type, Marketing Channel.
- Creative briefs. Write down goal, message, audience and requirements
  before creative work starts. Entities: Creative Briefs.
- Campaign results. Record results such as leads, clicks and revenue for a
  campaign by date. Entities: Campaign Results, Metrics, Campaigns.
- Project templates. Set up the usual steps of a kind of project once and
  start new projects from them. Entities: Project Templates, Template Tasks,
  Projects. Enums: Project Type.
- Marketing plans. Write the plan of a year or quarter with its priorities
  and group the campaigns under it. Entities: Marketing Plans, Campaigns.

**Also available:**

- Target audiences. Describe the audiences once and choose them for
  campaigns. Entities: Target Audiences, Campaigns.
- Brand guidelines. Publish the rules for logo, color, type and tone where
  everyone can read them. Entities: Brand Guidelines.
- Promoted products. Link campaigns to the products or services they
  promote. Entities: Products, Campaigns.
- Resource planning. Plan who works on what for how many hours and see who
  is overbooked. Entities: Resource Allocations, Team Members, Projects.
  Enums: Job Role.
- Usage rights. Keep the license terms of bought images, music and other
  content, with where and until when each may be used. Entities: Usage Rights,
  Assets.
- Approval workflows. Set up once who must review which kind of work in
  which order, such as brand first and then legal. Entities: Approval Stages,
  Approval Workflows, Deliverables, Proofs, Review Decisions.
- Marketing goals. Set measurable targets and link campaigns to the target
  they serve. Entities: Marketing Goals, Metrics. Enums: Goal Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Asset collections. Entities: Asset Collections, Assets, Collection
  Assets.
- Invoices. Entities: Invoices, Vendors.
- Milestones. Entities: Milestones.
- Purchase orders. Entities: Budget Lines, Purchase Orders, Vendors.
- Campaign targets. Entities: Campaign Results, Campaign Targets, Metrics.
- Vendor contacts. Entities: Vendor Contacts, Vendors.
- Project status updates. Entities: Projects, Status Updates.
- Asset versions. Entities: Asset Versions, Assets.
- Campaign approvals. Entities: Campaign Approvals.
- Request forms. Entities: Form Answers, Form Questions, Request Forms,
  Work Requests.
- Vendor contracts. Entities: Vendor Contracts, Vendors.
- Design templates. Entities: Design Templates.
- Event planning. Entities: Campaigns, Events.
- Time tracking. Entities: Projects, Team Members, Time Entries.
- Campaign templates. Entities: Campaign Templates, Template Activities.
- GL accounts. Entities: Budget Lines, Expenses, GL Accounts.
- Project teams. Entities: Project Team Members, Projects.
- Multiple brands. Entities: Brands.
- Spend forecasts. Entities: Budget Lines, Spend Forecasts.
- Asset share links. Entities: Asset Share Links, Assets.
- Brief templates. Entities: Brief Templates, Creative Briefs.
- Expense allocations. Entities: Budget Lines, Expense Allocations,
  Expenses.
- Media plans. Entities: Campaigns, Media Placements, Vendors.
- Publishing schedule. Entities: Campaigns, Deliverables, Publications.
- Regions. Entities: Regions.
- Budget transfers. Entities: Budget Lines, Budget Transfers, Budgets.
- Content ideas. Entities: Content Ideas.
- Advertising claims. Entities: Advertising Claims, Claim Evidence.
- Influencer partnerships. Entities: Influencer Agreements, Influencers.
- Offers. Entities: Offers.
- Campaign teams. Entities: Campaign Members, Campaigns.
- Marketing material orders. Entities: Marketing Materials, Material Order
  Lines, Material Orders.
- Planning around time off. Entities: Resource Allocations, Team Members,
  Time Off.
- Talent releases. Entities: Assets, Talent Releases.
- Brand compliance checks. Entities: Brand Guidelines, Compliance Checks,
  Proofs.
- Disclaimers. Entities: Disclaimers.
- File upload requests. Entities: Assets, Upload Requests.
- Review checklists. Entities: Checklist Answers, Checklist Items, Proofs,
  Review Checklists.
- Sprints. Entities: Projects, Sprints.
- Timesheet approval. Entities: Team Members, Time Entries, Timesheets.
- Translations. Entities: Deliverables, Translations.
- Hourly rates. Entities: Hourly Rates, Projects, Time Entries.
- Project risks. Entities: Project Risks.
- Foreign currency spend. Entities: Budgets, Currencies, Exchange Rates,
  Expenses.
- Budget scenarios. Entities: Budget Lines, Budget Scenarios, Budgets,
  Scenario Amounts.
- Shared cost rules. Entities: Budget Lines, Expense Allocations,
  Expenses, Shared Cost Rule Lines, Shared Cost Rules.
- Asset categories. Entities: Asset Categories, Assets.
- Cost centers. Entities: Budget Lines, Cost Centers, Expenses.
- Grouped media plans. Entities: Media Placements, Media Plans.
- Invoice lines. Entities: Budget Lines, Invoice Lines, Invoices.
- Media outlets. Entities: Media Outlets, Media Placements.
- Purchase order lines. Entities: Budget Lines, Purchase Order Lines,
  Purchase Orders.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Cost Centers, Currencies, Departments, Exchange Rates, GL
  Accounts, Invoices, Products, Purchase Order Lines, Purchase Orders, Time
  Off, Vendors)
- Procurement (Cost Centers, Currencies, Departments, Exchange Rates, GL
  Accounts, Invoices, Purchase Order Lines, Purchase Orders, Vendors)
- Marketing Automation
- Customer Relationship Management (Currencies, Products)
- Marketing Analytics
- Event Management
- Partner Marketing Funds
- Human Resources (Cost Centers, Departments, Time Off)
- Social Media Management
- Web Content Management (Products)

Similar products: Aprimo, Wrike, Adobe Workfront, CoSchedule, Lytho,
Optimizely Content Marketing Platform, Uptempo, Planful for Marketing,
IntelligenceBank.

**Notes (modeling facts the build applies):**

- Starting a Project from a Project Template creates one Deliverable for
  each Template Task, due by its duration.
- Deliverables record the evidence for their objective claims (FTC
  advertising substantiation).
- Deliverables record an endorser's connection to the company and its
  disclosure (FTC endorsement rules).
- Deliverables record whether they show an AI-made performer and how this is
  disclosed (New York advertising law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Markup on images, PDFs and videos (Proofs, Review Decisions): Let
  reviewers draw and comment directly on a proof and compare two versions
  side by side.
- File conversion (Assets): Create other sizes and formats of an image or
  video.
- Result import from ad and analytics tools (Campaign Results): Fetch
  figures such as clicks, leads and spend from ad platforms and analytics
  tools on a schedule.
- Design tool connection (Assets, Proofs): Let designers open, save and
  submit files from Adobe Creative Cloud or similar programs.
- Marketing calendar in Outlook or Google Calendar (Campaigns, Marketing
  Activities): Show campaign and activity dates in the calendars people
  already use.
- Text drafting with AI (Creative Briefs, Deliverables): Draft briefs,
  copy or images with an AI service for people to edit.
- Actual cost import from accounting (Budget Lines, Expenses): Bring
  posted and paid amounts from the accounting system into expenses.
- File storage connection (Assets, Deliverables): Link files kept in
  Google Drive, OneDrive, Dropbox or Box.
- Publishing to channels (Assets, Marketing Activities): Send approved
  assets and content to the website system or the social media accounts.
- Campaign exchange with the CRM (Campaign Results, Campaigns): Send
  campaigns to the CRM and bring lead and revenue totals back.
- Automatic image tagging (Asset Tags, Assets): Recognize what an image or
  video shows and suggest tags.
- Automatic brand and compliance check (Brand Guidelines, Proofs): Check
  text and images against the brand rules and required statements with
  artificial intelligence before a person reviews them.
- Email campaign sync (Marketing Activities): Show emails from the email
  marketing tool in the marketing calendar.
- Invoice capture from email (Expenses, Invoices): Read invoices sent to
  an email address and enter their data.
- Online editing of design templates (Design Templates): Let people fill
  in a locked design template in the browser and produce the finished file.
- Removal of expired assets (Assets, Usage Rights): Take an asset out of
  the library and shared links on the day its rights end.
- Stock image search (Assets): Search a stock image provider and bring
  licensed images into the library.
- Purchase order import (Purchase Orders): Take over purchase orders from
  the purchasing or ERP system.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `mrm` ("Marketing Resource Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Asset collections, Invoices, Milestones, Purchase orders, Campaign
   targets and 47 more. Just ask if you want to see the full list." This is
   information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Work requests, Asset library,
   Expense tracking, Marketing activities, Creative briefs, Campaign
   results, Project templates, Marketing plans), and apply any feature
   choices already named in the request. Also available features (Target
   audiences, Brand guidelines, Promoted products, Resource planning, Usage
   rights, Approval workflows, Marketing goals) are included only when the
   request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Marketing Resource Management" with slug `mrm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `mrm-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
