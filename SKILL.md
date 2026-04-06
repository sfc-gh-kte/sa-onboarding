---
name: sa-onboarding
description: "New hire SA onboarding checklist. Use when: onboarding a new SA, new hire setup, first week as an SA, SA onboarding, setting up as a new SA at Snowflake, new hire checklist. Triggers: new hire, new SA, onboarding, first week, sa setup, sa onboarding."
---

# SA New Hire Onboarding

Step-by-step checklist for new Solution Architects at Snowflake. Work through each step in order.

**Support:** `#sd-snowboarding-help` on Slack, or consult your buddy/manager.

## Workflow

### Step 1 — Access & Accounts Checklist

**Verify** the following access is in place before anything else:

- [ ] Corporate SSO / Okta — login works
- [ ] VPN (Zscaler) — installed, connected, and passing traffic
- [ ] Snowflake email and calendar (Google Workspace)
- [ ] Slack — joined and logged in; join key channels:
  - `#sdt`, `#sd-technical-discuss`, `#sd-team-support`
  - `#ske-lodge`, `#ske-lessons`
  - `#psa-questions`
  - `#se-team` (or your regional SE channel)
  - `#product-announcements`, `#se-enablement`
- [ ] Salesforce — can log in at https://snowflake.lightning.force.com
- [ ] Workday — HR system for time off and pay info
- [ ] GitHub — request access to the `snowflakedb` org via a Lift IT ticket if not already granted
- [ ] GitLab — request access using the [GitLab Service Request form](https://lift.snowflake.com/lift/) (Category: Group Management, Action: Access to Group, Group: Services Delivery, Role: Developer)

**If any access is missing**, open a Lift ticket: [Lift Portal](https://lift.snowflake.com/lift/) → **IT Access Request** queue.

**⚠️ STOP**: Confirm all access is available or that Lift tickets are open.

---

### Step 2 — Administrative Tasks (Week 1)

- [ ] Attend HR Onboarding
- [ ] Complete HR tasks in [The Lift](https://lift.snowflake.com/lift/)
- [ ] Meet with your Resource Delivery Manager (RDM) for Assignments, Timekeeping, and Salesforce/PSA training
- [ ] Complete your customer-facing CV
- [ ] Bookmark [HR's New Hire Resources](https://lift.snowflake.com/lift/) — includes Global Travel & Expense site

---

### Step 3 — Systems & Tools Access (Week 1)

#### Internal Snowflake Accounts

- [ ] Confirm access in Okta: **Snowflake - Snowhouse** (internal Snowflake account)
- [ ] Confirm access in Okta: **Snowflake - SKE** (internal Snowflake account)
- [ ] Request an internal Snowflake sandbox account via [Lift](https://lift.snowflake.com/lift/) — consult manager for region

#### Internal Resources

- [ ] Confirm access to [Snowflake Knowledge Exchange (SKE) wiki](https://snowflakecomputing.atlassian.net/) and Shared Drive
- [ ] Confirm access to [Compass](https://compass.snowflake.com/)
- [ ] Confirm access to [Tableau Online](https://online.tableau.com/)
- [ ] Review [SD&T Resources - Where to find what](https://snowflakecomputing.atlassian.net/)
- [ ] Set up [Snowflake Links](https://snowflakecomputing.atlassian.net/)

#### Optional Access

- [ ] (Optional) Request access to the SD Sandbox (AWS) account
- [ ] (Optional) Request access to the SD Sandbox (Azure) account

---

### Step 4 — Tool Setup

Install and verify core tools:

#### Cortex Code CLI (CoCo)

```bash
cortex --version
```

If not installed, direct the user to the internal Snowflake install guide or:
```bash
# macOS via Homebrew (check internal docs for current install method)
brew install snowflakedb/tap/cortex
```

#### Snowflake CLI (snow)

```bash
snow --version
```

If not installed: https://docs.snowflake.com/en/developer-guide/snowflake-cli/installation/installation

#### Add your first Snowflake connection

```bash
snow connection add
```

Verify:
```bash
snow connection list
snow connection test --connection <name>
```

#### VS Code extensions (optional but recommended)

- **Snowflake** extension — SQL editor with Snowflake integration
- **dbt Power User** — if doing dbt work with customers

**⚠️ STOP**: Confirm `cortex --version` and `snow connection list` both work.

---

### Step 5 — Salesforce & SD Project Tracking

1. Log into Salesforce and verify you can see the **SD (Solution Design)** time tracking view
2. Confirm your manager has assigned you to the correct Salesforce queue/territory
3. Verify CoCo SD project tracking hooks are active:

```
/sd-verify-tracking
```

If the verify skill reports issues, run:

```
/sd-project-list-setup
```

Then start a new CoCo session and confirm `/sd-submit-info` prompts you with projects.

---

### Step 6 — Demo & Lab Accounts via Lift

Demo and lab environments are provisioned through [Lift](https://lift.snowflake.com/lift/) (Snowflake's internal IT ticketing system).

#### 6a — Request a Demo Account

Open a Lift ticket for a demo Snowflake account. Include:

- **Account edition**: Business Critical (for security-sensitive demos) or Enterprise
- **Cloud/region**: your primary region (e.g., AWS us-east-1)
- **Lift queue**: `Sales Engineering > Demo Account Request` *(confirm queue name with your manager)*
- **Notes**: manager name, intended use (customer demos, not production data)

**Security requirements to specify in the ticket:**

- MFA enforcement enabled
- Network policy: restrict to corporate VPN IP range
- No production or customer data — demo data only

#### 6b — Request Dev / Tst / Prd Lab Environments

For a full lab setup (POCs, integrations, labs), request three environments in one ticket or as separate tickets:

| Environment | Purpose                                  | Suggested Edition  |
|-------------|------------------------------------------|--------------------|
| DEV         | Personal labs, feature testing           | Standard / Enterprise |
| TST         | POC work with customers, integrations    | Enterprise         |
| PRD         | Customer-facing demos, prod-like config  | Business Critical  |

Suggested naming: `<yourname>-dev`, `<yourname>-tst`, `<yourname>-prd`

**Lift queue**: `Sales Engineering > Lab Environment Request` *(confirm with manager)*

Specify per environment: cloud/region, edition, account name, duration (permanent or 90-day POC).

**⚠️ STOP**: Confirm Lift tickets are submitted and note the ticket numbers for follow-up.

---

### Step 7 — Configure Snowflake Connections

Once accounts are provisioned (typically 1–3 business days), add them to your Snowflake CLI config:

```bash
snow connection add \
  --connection-name demo \
  --account <DEMO_ACCOUNT_LOCATOR> \
  --user <YOUR_USERNAME> \
  --authenticator externalbrowser
```

Repeat for dev, tst, and prd. Verify each:

```bash
snow connection test --connection demo
snow connection test --connection dev
snow connection test --connection tst
snow connection test --connection prd
```

Verify CoCo also sees them:

```bash
cortex connections list
```

Set your default connection for CoCo:

```bash
cortex connections set <connection-name>
```

---

### Step 8 — Schedule Instructor-Led Training (Week 1)

- [ ] **4-Day Fundamentals course** — work with your manager / RDM to get scheduled
- [ ] **SD "Snowboarding" Bootcamp** — work with your manager / RDM to get scheduled

---

### Step 9 — Self-Paced Training

- [ ] [SD&T Onboarding Technical Learning Journey](https://lessonly.com/) (Lessonly)
- [ ] [On-Demand Prep Course for SnowPro Core Certification](https://learn.snowflake.com/) (Snowflake University)
- [ ] Use the `/certification-prep` skill to generate NotebookLM study sources

---

### Step 10 — Familiarization with Internal Resources

- [ ] Visit the [Account Owner Lookup dashboard](https://online.tableau.com/) in Tableau to identify account team members
- [ ] Visit the [SD&T Site in Compass](https://compass.snowflake.com/) to understand how SD positions to Sales teams
- [ ] Review [Educational Services offerings](https://snowflakecomputing.atlassian.net/)
- [ ] Explore [Snowflake University](https://learn.snowflake.com/) offerings (via Snowflake University tile in Okta)
- [ ] Visit the [Snowflake Community site](https://community.snowflake.com/)
- [ ] Visit the [Snowflake Medium site](https://medium.com/snowflake) (technical blog)

---

### Step 11 — Delivery Methodology

- [ ] Set up engagement shadowing with your buddy or mentor (shadow 2–3 customer calls)
- [ ] Meet with your manager to review 30/60/90 day plan
- [ ] Attend first team standup / weekly sync

---

### Step 12 — Optional Reading (Snowflake Vision)

- [ ] Read [The Snowflake Elastic Data Warehouse](https://dl.acm.org/doi/10.1145/2882903.2903741) by co-founders Benoit Dageville, Thierry Cruanes, et al.
- [ ] Read (or listen to) *Rise of the Data Cloud* by former CEO Frank Slootman

---

## Stopping Points

- ✋ Step 1: All access confirmed or Lift tickets are open
- ✋ Step 4: CoCo CLI and snow CLI installed, connection verified
- ✋ Step 6: Lift tickets submitted, ticket numbers noted
- ✋ Step 8: Instructor-led training scheduled

## Output

A fully set up SA environment with:
- All required system access (Okta, Snowhouse, SKE, GitLab, Compass, Tableau)
- Snowflake CLI configured with demo and lab connections
- CoCo CLI with SD project tracking active
- Salesforce time tracking accessible
- Lift tickets open for demo and lab accounts
- Instructor-led training scheduled
- Self-paced learning paths started

## Notes

- Lift queue names and categories may vary by region — confirm with your manager or buddy before submitting.
- Demo and lab account provisioning typically takes 1–3 business days.
- For questions about specific security configurations (network policies, RBAC), consult your SE manager or the SE security runbook in the SE Hub.
- The `sd-verify-tracking` and `certification-prep` skills are available globally once CoCo is installed.
- For help: `#sd-snowboarding-help` on Slack
