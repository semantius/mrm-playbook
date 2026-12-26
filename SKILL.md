---
name: mrm-playbook
description: >-
  Build a free Marketing Resource Management (MRM) module on Semantius. Use
  for requests to build an MRM, campaign planning, marketing budget or
  marketing calendar system, in any wording. Typical entities: Campaign,
  Deliverable, Marketing Activity, Approval Decision, Publication, Marketing
  Project, Budget Line, Marketing Budget, Creative Brief, Marketing Request,
  Department, Marketing Expense. Agent-first system of record: entities,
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

- Campaign planning. Entities: Campaign. Enums: Campaign Type.
- Deliverable production tracking. Entities: Deliverable. Enums: Deliverable
  Type.

**Common:**

- Campaign activities. Entities: Marketing Activity. Enums: Marketing
  Channel.
- Review and approval. Entities: Approval Decision, Deliverable.
- Content calendar. Entities: Publication, Deliverable. Enums: Deliverable
  Type, Marketing Channel.
- Marketing projects. Entities: Deliverable, Marketing Project. Enums:
  Deliverable Type.
- Marketing budgets. Entities: Budget Line, Marketing Budget. Enums: Expense
  Category.
- Creative briefs. Entities: Creative Brief.
- Marketing requests. Entities: Marketing Request, Department. Enums:
  Request Type.
- Expense tracking. Entities: Marketing Budget, Marketing Expense. Enums:
  Expense Category.

**Also available:**

- Asset library. Entities: Digital Asset. Enums: Asset Type.
- Marketing plans. Entities: Marketing Plan.
- Project templates. Entities: Project Template, Template Deliverable,
  Deliverable, Marketing Project.
- Vendor directory. Entities: Vendor. Enums: Supplier Category.
- Approval routes. Entities: Approval Route, Approval Route Step, Approval
  Decision, Deliverable. Enums: Deliverable Type.
- Asset tagging. Entities: Asset Tag, Digital Asset.
- Project milestones. Entities: Project Milestone, Marketing Project.
- Project teams. Entities: Project Member, Marketing Project. Enums:
  Marketing Role.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Campaign milestones. Entities: Campaign Milestone.
- Campaign results. Entities: Campaign Result, Performance Metric.
- Campaign templates. Entities: Campaign Template, Campaign Template
  Activity, Marketing Activity.
- Marketing goals. Entities: Marketing Goal.
- Products promoted. Entities: Product.
- Target audiences. Entities: Target Audience.
- Asset collections. Entities: Asset Collection, Digital Asset.
- Brand guidelines. Entities: Brand, Brand Guideline.
- Review rounds. Entities: Approval Decision, Deliverable, Review Round.
- Budget split by department. Entities: Budget Line, Department, Marketing
  Budget.
- Capacity planning. Entities: Marketing Project, Team Member, Work
  Assignment.
- Content ideas. Entities: Content Idea.
- Marketing programs. Entities: Marketing Program.
- Purchase orders. Entities: Marketing Budget, Purchase Order, Vendor.
- Regional marketing. Entities: Region.
- Vendor invoices. Entities: Vendor, Vendor Invoice.
- Brand templates. Entities: Brand Template.
- Time tracking. Entities: Marketing Project, Time Entry.
- Agency work agreements. Entities: Statement of Work, Vendor.
- Budget requests. Entities: Budget Request, Marketing Budget.
- Key messages. Entities: Key Message.
- Product launches. Entities: Product, Product Launch.
- Shared cost splitting. Entities: Budget Line, Expense Split, Marketing
  Budget, Marketing Expense.
- Usage rights. Entities: Digital Asset, Usage License.
- Vendor contracts. Entities: Vendor, Vendor Contract.
- Budget transfers. Entities: Budget Line, Budget Transfer, Marketing
  Budget.
- Ledger account coding. Entities: Ledger Account, Marketing Expense.
- Budgets in several currencies. Entities: Currency, Exchange Rate,
  Marketing Budget, Marketing Expense.
- Changing hours in capacity planning. Entities: Marketing Project, Team
  Capacity, Team Member, Work Assignment.
- Claim substantiation. Entities: Claim Evidence, Marketing Claim.
- Endorsements and testimonials. Entities: Endorsement.
- Influencer agreements. Entities: Endorsement, Endorser.
- Itemized purchase orders. Entities: Marketing Budget, Purchase Order,
  Purchase Order Line, Vendor.
- Labor cost rates. Entities: Hourly Rate, Marketing Project, Time Entry.
- Promotional material ordering. Entities: Location, Material Order,
  Material Order Line, Promotional Item.
- Promotional offers. Entities: Promotional Offer.
- Shared campaign funding. Entities: Budget Line, Funding Share, Marketing
  Budget.
- Talent releases. Entities: Digital Asset, Talent Release.
- Translated versions. Entities: Deliverable, Localized Version.
- Work sprints. Entities: Deliverable, Work Sprint.
- Timesheet approval. Entities: Marketing Project, Time Entry, Timesheet.
- Vendor rates. Entities: Vendor, Vendor Rate.
- Project risks. Entities: Marketing Project, Project Risk.
- Shared cost rules. Entities: Budget Line, Expense Split, Marketing
  Budget, Marketing Expense, Shared Cost Rule, Shared Cost Rule Share.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Marketing Automation
- Web Content Management
- Customer Relationship Management (Currency, Product, Region)
- Accounting (Currency, Department, Exchange Rate, Ledger Account,
  Location, Product, Purchase Order, Vendor, Vendor Invoice)
- Procurement (Currency, Department, Exchange Rate, Ledger Account,
  Location, Purchase Order, Vendor, Vendor Invoice)
- Event Management
- Marketing Analytics
- Human Resources (Department, Location)
- Channel Partner Management
- Public Relations
- Media Buying

Similar products: Aprimo, Optimizely Content Marketing Platform, Lytho,
Uptempo, Adobe Workfront, Planful for Marketing, Wrike, CoSchedule,
IntelligenceBank.

**Notes (modeling facts the build applies):**

- Marketing Activity holds its kind, such as mailing, webinar or ad, as a
  field.
- Deliverable records whether it shows an AI-generated person and that this
  is disclosed (New York advertising law).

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
   Campaign milestones, Campaign results, Campaign templates, Marketing
   goals, Products promoted and 39 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Campaign activities, Review and
   approval, Content calendar, Marketing projects, Marketing budgets,
   Creative briefs, Marketing requests, Expense tracking), and apply any
   feature choices already named in the request. Also available features
   (Asset library, Marketing plans, Project templates, Vendor directory,
   Approval routes, Asset tagging, Project milestones, Project teams) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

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
