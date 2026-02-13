# Core Entities & Navigation SSOT

This document is the single source of truth (SSOT) for the OpenClaw Directory information architecture, naming taxonomy, and page-level acceptance criteria.

## 1) Product Scope

The product enables users to discover, evaluate, submit, and moderate skills. The canonical top-level pages are:

1. Home
2. Categories
3. Skill Detail
4. Submit
5. Trends
6. Tips
7. Admin Moderation

---

## 2) Core Entities

## 2.1 Category
A high-level grouping used for browse navigation.

**Required fields**
- `id` (UUID/string)
- `slug` (kebab-case, unique)
- `name` (Title Case, unique)
- `description` (1-2 sentences)
- `is_active` (boolean)
- `sort_order` (integer)

**Relationships**
- One Category has many Skills.

## 2.2 Tag
A cross-cutting descriptor used for filtering and metadata.

**Required fields**
- `id` (UUID/string)
- `slug` (kebab-case, unique)
- `name` (Title Case, unique)
- `group` (one of: Complexity, Capability, Integration, Audience, Quality)
- `is_active` (boolean)

**Relationships**
- A Tag has many Skills.
- A Skill has many Tags.

## 2.3 Skill
A user-consumable directory item.

**Required fields**
- `id` (UUID/string)
- `slug` (kebab-case, unique)
- `name` (Title Case)
- `summary` (max 200 chars)
- `description` (markdown/rich text)
- `category_id` (foreign key)
- `tags` (0..n tag ids)
- `author_name`
- `source_url` (valid URL)
- `status` (`draft`, `pending_review`, `approved`, `rejected`, `archived`)
- `created_at`, `updated_at`

**Optional fields**
- `logo_url`
- `version`
- `last_verified_at`

**Relationships**
- One Skill belongs to one Category.
- One Skill has many Tags.
- One Skill has many Moderation Events.

## 2.4 Submission
A workflow record created when a user submits a skill.

**Required fields**
- `id`
- `skill_payload` (normalized draft skill data)
- `submitter_email`
- `status` (`pending_review`, `changes_requested`, `approved`, `rejected`)
- `created_at`, `updated_at`

**Relationships**
- One Submission becomes zero or one Skill.
- One Submission has many Moderation Events.

## 2.5 Moderation Event
Audit log entry for admin actions.

**Required fields**
- `id`
- `target_type` (`skill` | `submission`)
- `target_id`
- `action` (`approve`, `reject`, `request_changes`, `archive`, `restore`, `edit_metadata`)
- `reason` (required for reject/request_changes)
- `actor_id`
- `created_at`

---

## 3) Navigation Model

## 3.1 Global Navigation
- Home (`/`)
- Categories (`/categories`)
- Trends (`/trends`)
- Tips (`/tips`)
- Submit (`/submit`)
- Admin Moderation (`/admin/moderation`) — role gated

## 3.2 Primary Browse Paths
- Home → Category preview → Categories list → Skill Detail
- Home/Trends/Tips modules → Skill Detail
- Submit → confirmation → pending moderation state
- Admin Moderation → item queue → item action

## 3.3 Breadcrumb Rules
- Categories page: `Home / Categories`
- Skill detail page: `Home / Categories / {Category} / {Skill Name}`
- Admin pages: `Home / Admin / Moderation`

---

## 4) Canonical Initial Categories (10)

These are the initial categories and must be treated as canonical unless changed by explicit product decision.

1. Writing
2. Coding
3. Research
4. Data Analysis
5. Design
6. Education
7. Productivity
8. Marketing
9. Operations
10. Customer Support

---

## 5) Canonical Initial Tags (30)

## 5.1 Complexity
- Beginner
- Intermediate
- Advanced

## 5.2 Capability
- Automation
- Brainstorming
- Debugging
- Documentation
- Ideation
- Planning
- Prompting
- Summarization
- Translation
- Workflow

## 5.3 Integration
- API
- Browser
- Chat
- CLI
- CMS
- GitHub
- Google Workspace
- Notion
- Slack
- Spreadsheet

## 5.4 Audience
- Developer
- Educator
- Founder
- Manager
- Marketer
- Student

## 5.5 Quality
- Curated
- Open Source
- Verified

---

## 6) Taxonomy Naming Rules (Strict)

These rules apply to all Categories and Tags.

1. **Canonical label format**: Title Case (e.g., `Data Analysis`, `Open Source`).
2. **Canonical slug format**: lowercase kebab-case (e.g., `data-analysis`, `open-source`).
3. **No duplicate semantics**: synonyms are not allowed simultaneously (e.g., do not allow both `Dev` and `Developer`).
4. **No singular/plural duplicates**:
   - Use **mass noun or singular adjective/noun** where possible (`Marketing`, not `Marketings`; `Developer`, not `Developers`).
   - If a term is naturally plural in common usage, define one canonical form and ban alternatives.
5. **Acronyms**:
   - Display name may keep uppercase acronym (`API`, `CLI`, `CMS`).
   - Slug must still be lowercase (`api`, `cli`, `cms`).
6. **Length constraints**:
   - Name: 2-30 characters.
   - Slug: 2-40 characters.
7. **Character constraints**:
   - Names: letters, spaces, ampersand allowed only if approved.
   - Slugs: `[a-z0-9-]` only.
8. **Single concept rule**: each label maps to one concept (no compound tags like `Beginner-Developer`).
9. **De-duplication process**:
   - On create/update, normalize to lowercase trimmed token.
   - Check exact slug uniqueness.
   - Check configured alias map (e.g., `dev` → `Developer`, `docs` → `Documentation`).
   - If conflict, reject and return canonical replacement.
10. **Governance**:
   - Only admins can create new categories.
   - Tags can be proposed by editors but require admin approval.

---

## 7) Page Acceptance Criteria

## 7.1 Home (`/`)
1. Shows global navigation links to all public pages.
2. Shows featured skills with at least: name, category, 1-3 tags, and link to Skill Detail.
3. Shows category quick links for all active categories.
4. Search input routes to Categories (or unified results) with query retained.
5. Page loads without authentication.

## 7.2 Categories (`/categories`)
1. Lists all active categories sorted by `sort_order` then `name`.
2. Selecting a category shows skills only from that category.
3. Tag filters can be multi-select and are ANDed unless product decides otherwise.
4. URL is shareable and preserves filter state (query params).
5. Each skill card links to canonical Skill Detail URL.

## 7.3 Skill Detail (`/skills/{slug}`)
1. Resolves by unique skill slug.
2. Shows required skill metadata: name, summary, category, tags, source URL, last updated.
3. Displays status badge only for admin/editor roles when non-public.
4. Broken/unknown slug returns a user-friendly 404 state.
5. Includes path back to Categories via breadcrumb.

## 7.4 Submit (`/submit`)
1. Form captures all required submission fields.
2. Client-side and server-side validation enforce taxonomy naming rules for new proposed labels.
3. Successful submit creates Submission with `pending_review` status.
4. User sees confirmation state with submission reference ID.
5. Spam prevention is enabled (rate limit and/or anti-bot control).

## 7.5 Trends (`/trends`)
1. Shows trending skills over a defined time window (default: last 30 days).
2. Trend metric is explicitly labeled (e.g., views, saves, clicks).
3. Supports filtering by category.
4. Each trend item links to Skill Detail.
5. Empty-state copy is shown when insufficient data exists.

## 7.6 Tips (`/tips`)
1. Lists practical guidance content for discovering and using skills.
2. Every tip card includes title, summary, and destination URL.
3. Tips are categorized or tagged for filtering.
4. Content is readable without authentication.
5. Last-updated date is visible on each tip detail (if tip detail exists).

## 7.7 Admin Moderation (`/admin/moderation`)
1. Requires authenticated admin role; non-admin receives access denied.
2. Queue shows pending submissions and pending skill edits.
3. Admin can approve, reject, or request changes with recorded reason.
4. Every action creates a Moderation Event audit log.
5. Queue updates status immediately (optimistic or post-refresh) and remains consistent with persisted data.

---

## 8) Definition of Done for Taxonomy Changes

A taxonomy update is complete only when all conditions are met:
- Category/Tag label and slug pass strict naming rules.
- No duplicate or alias conflict exists.
- Navigation and filters reflect new or updated taxonomy.
- Acceptance criteria on impacted pages still pass.
- Change is recorded in this SSOT document.
