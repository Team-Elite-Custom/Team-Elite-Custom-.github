# Elite Custom Couriers — Business Operating System
## CLAUDE.md — Live Context File for Claude Code Sessions

> **PRIMARY FILE:** `ecc-business-os.html` (single self-contained file, no build step, no server)
> **Login password:** `ECC-2026`
> **Owner:** Kellymei Vida Hetaraka — Auckland, NZ
> **Business:** Elite Custom Couriers (ECC) — Auckland last-mile logistics

---

## 🏗️ Architecture Overview

This is a **single HTML file Business Operating System** — all CSS, JS, and HTML inline.
No framework. No bundler. No external dependencies except:
- Chart.js 4.4.1 → `https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js`
- Google Fonts → Inter (UI) + JetBrains Mono (code/data)

### File structure (conceptual, all inside one HTML)
```
ecc-business-os.html
├── <style>         CSS variables + all component styles
├── #login-screen   Password gate (ECC-2026)
├── #app            Main app shell (hidden until login)
│   ├── .topbar     Logo, clock, env badge, user, logout
│   ├── .sidebar    10 nav tabs with reactive badges
│   └── .content    10 .page divs (one per tab)
└── <script>        STATE engine, all render functions, all intervals
```

---

## 🎨 Design System — NEVER CHANGE WITHOUT APPROVAL

```css
--P:#005788       /* Primary blue */
--P2:#003d61      /* Primary dark */
--P3:#0a1628      /* Primary deepest */
--A:#D4AF37       /* Gold accent */
--A2:#f5dc6e      /* Gold light */
--S:#22EB57       /* Success green */
--W:#FFB000       /* Warning amber */
--C:#C63628       /* Critical red */
--bg:#0a0f1a      /* Page background */
--bg2:#0d1626     /* Sidebar/topbar */
--bg3:#111c2e     /* Card background */
--panel:rgba(0,87,136,0.14)
--bdr:rgba(0,87,136,0.3)
--bdr2:rgba(212,175,55,0.25)
--txt:#dce8f4
--muted:#6e88a0
--muted2:#4a5f72
```

---

## 🧠 STATE ENGINE — Core of the app

All live data lives in `window.STATE`. **Always call `renderAll()` after any mutation.**

```javascript
const STATE = {
  decisions: [
    // Array of decision objects:
    // {id, title, impact (NZD), risk ('High'|'Medium'|'Low'), status ('Awaiting Founder'|'Approved'|'Rejected'), age}
  ],
  pending: 12,          // Awaiting Founder count
  approved: 48,         // Approved count
  rejected: 6,          // Rejected count
  auditLog: [],         // Audit trail entries
  wfLog: [],            // Workflow webhook payload log
  wfWebhookCount: 247,  // Total webhooks fired (increments on tick)
  wfQueueLen: 3         // Active queue length
};
```

### Key functions
```javascript
approveDecision(id)   // Sets status='Approved', STATE.approved++, STATE.pending--, logs audit, fires ops log, toast
rejectDecision(id)    // Sets status='Rejected', STATE.rejected++, STATE.pending--, logs audit, fires ops log, toast
renderAll()           // Re-renders decisions table, founder table, stat badges, page 6 status bar
renderDecisions()     // Renders #decisions-tbody
renderFounderTable()  // Renders #founder-tbody
updateStatBadges()    // Updates all sidebar badges + stat cards
logAudit(id, action, outcome)  // Pushes to STATE.auditLog, re-renders #audit-tbody
addWFLog(type, msg, status)    // Pushes to STATE.wfLog, re-renders #wf-payload-log
fireOpsLog(type, msg)          // Pushes to ops log on page 7
notify(msg, type)              // Toast notification bottom-right ('success'|'warn'|'error')
openModal(key)        // Creates modal overlay. Keys: 'new-decision'|'new-workflow'|'insurance'
closeModal()          // Removes #modal-active
triggerWF(name)       // Manual workflow trigger, fires addWFLog + notify
```

---

## 📑 10-Page Navigation

| # | Tab Name | Page ID | Key content |
|---|----------|---------|-------------|
| 1 | Executive Command | `#page-exec` | 5 stat cards, approval trend (line chart), financial pipeline (bar chart 72.7%), decisions table with Approve/Reject/View, risk donut |
| 2 | Founder Workbench | `#page-founder` | 4 stats, pending decisions table (inline approve/reject), response time gauge (1.6 days), turnaround line chart, risk donut |
| 3 | Security Operations | `#page-security` | 4 stats, stacked bar security timeline, event categories donut, high-risk events table (SEC-0087/0086/0084 Blocked) |
| 4 | Audit Analytics | `#page-audit` | 4 stats, audit volume bar chart, event types donut, audit log table (live, populated by approvals/rejections) |
| 5 | Compliance Dashboard | `#page-compliance` | 4 tiles, compliance score trend line, control status donut, CO1–CO6 assessment table, Compliant banner |
| 6 | Decision Detail | `#page-decision` | Workflow status bar (5 stages), Approve/Reject/Export buttons, 3-col grid (Info + Business Case + Approval History timeline). Status bar updates reactively. |
| 7 | Operations Centre | `#page-ops` | 4 live stats, ECC-01 & ECC-02 van blocks (route/speed every 10s), Super Agent log (every 5s, 15 rotating msgs) |
| 8 | Deployment | `#page-deploy` | 7 carrier API status table with latency badges |
| 9 | Workflows & Automation | `#page-workflows` | 4 stats, 8 workflow registry (▶ Run buttons), Webhook Payload Log (live), Contractor Settlement Calculator |
| 10 | Administration | `#page-admin` | Business registration details, Emerge account, H.Reailty NZBN, action items table |

**Navigation:** `showPage(id)` — sets `.active` on sidebar item + page div, destroys and re-creates all Chart.js instances for that page.

---

## 🚐 Fleet — Van Telemetry (Page 7)

```javascript
// ECC-01 route cycle (Manukau corridor)
vanRoutes['ECC-01'] = [
  {loc:'Manukau City Centre', speed:28},
  {loc:'Otahuhu Industrial', speed:45},
  {loc:'Mt Wellington', speed:52},
  {loc:'Penrose / AP', speed:38},
  {loc:'Ellerslie', speed:61}
];

// ECC-02 route cycle (Henderson / West)
vanRoutes['ECC-02'] = [
  {loc:'Henderson', speed:34},
  {loc:'Te Atatu Peninsula', speed:48},
  {loc:'Massey', speed:55},
  {loc:'Westgate', speed:42},
  {loc:'Royal Heights', speed:38}
];

// Updates every 10,000ms via setInterval
```

Both vans have status blocks showing: location, speed, current delivery, GPS status, and a coloured status badge (ACTIVE / EN ROUTE / etc.).

---

## 🤖 AI Assistant — "Aria" (floating bottom-right)

- Toggle: `toggleAI()` → opens/closes `#ai-panel`
- Send: `aiSend()` → reads textarea, calls `aiRespond(input)`
- Response: keyword-match against `AI_KNOWLEDGE.responses[]` array, 800–1500ms delay, typing indicator
- Quick actions: buttons that pre-fill common queries

### Keyword groups Aria responds to:
`pending/approval/awaiting` | `fleet/van/ecc-01/ecc-02` | `payout/contractor/settlement` |
`compliance/control/co1` | `loan/repayment/finance` | `carrier/webhook/nz post/aramex` |
`nzbn/register/gst/ird` | `security/breach/blocked` | `fuel/diesel/surcharge` | `revenue/profit/annual`

---

## 🔄 Background Intervals

```javascript
setInterval(superAgentTick, 5000)   // Ops log — rotates 15 ECC-specific log messages
setInterval(vanTelemetryTick, 10000) // Advances both van route positions
setInterval(simBackendTick, 8000)    // wfWebhookCount += random 1-3, fires WF payload log entry
```

---

## 💰 Financial Model

| Parameter | Value |
|-----------|-------|
| Annual revenue target | $277,236 NZD |
| Processing units/year | 30,804 |
| Yield floor | $9.50/unit |
| Contractor commission | 15% agency fee + $25 infrastructure fee |
| Fleet loan principal | $30,000 |
| Loan interest rate | 10.5% p.a. fixed |
| Loan term | 36 months |
| Monthly repayment | $974.87 |
| Total interest | $5,095.33 |
| Establishment fee | $230 |
| EBITDA target (V4) | $115,203 |
| Fuel efficiency | 8.2L/100km |
| Diesel baseline | $3.14/L (NZ avg), ceiling trigger $3.30/L |
| Fuel surcharge range | 2.5% – 6.8% |

---

## 🚚 Carrier Integrations (Page 8)

| Carrier | Type | Status |
|---------|------|--------|
| NZ Post | National parcels | ACTIVE |
| Freightways/NZ Couriers | B2B same-day | ACTIVE |
| Aramex NZ | Regional hub | ACTIVE |
| Sub60 | Urgent P2P | ACTIVE |
| UPS NZ | International final-mile | ACTIVE |
| Mainfreight | Heavy/LTL pallet | ACTIVE |
| Post Haste/Premier | Sub-regional overflow | ACTIVE |

Webhook payloads parsed into `UnifiedJobModel { id, originCarrier, trackingNumber, standardDimensions, deliveryZone, weight, operationalYield }`

---

## 🏢 Business Registration (Page 10)

- **Entity:** Elite Custom Couriers
- **Bank:** Emerge — `04-2014-0823285-21`
- **NZBN pending** (application in progress; H.Reailty NZBN `9429052578106` is NOT ECC's)
- **GST:** Registration required (above $60K threshold)
- **Address:** Flat 2, 37A Park Avenue, Ōtāhuhu, Auckland 1062

---

## 🛡️ Security & Proof-of-Delivery

- SHA-256 PoD ledger: hashes GPS + timestamp + customer signature on delivery completion
- Logged in Super Agent feed on page 7
- 3 high-risk security events on page 3: SEC-0087 (Blocked), SEC-0086 (Blocked), SEC-0084 (Blocked)
- Compliance controls: CO1–CO6 all passing

---

## ⚠️ Rules for Claude Code

1. **Never break the STATE engine.** Every approve/reject/create must call `renderAll()` after mutation.
2. **Never change the colour palette** without Kelly's explicit approval.
3. **Never add external CDN dependencies** — stays self-contained (Chart.js + Google Fonts already loaded).
4. **Chart.js instances must be destroyed before re-creating** on page navigation to prevent canvas conflicts.
5. **All modals created dynamically** (not hidden divs) — created on `openModal()`, removed on `closeModal()`.
6. **Aria (AI assistant) stays self-contained** — no live API calls, keyword-match only.
7. **Login gate password:** `ECC-2026` — do not change without instruction.
8. **Sensitive data** present in file: Emerge account number, address. Handle with care.

---

## 🔧 Common Tasks Reference

### Add a new decision to STATE
```javascript
STATE.decisions.unshift({
  id:'DEC-XXXX', title:'New Decision Title',
  impact:50000, risk:'Medium',
  status:'Awaiting Founder', age:'Just now'
});
STATE.pending++;
renderAll();
```

### Add a new nav page
1. Add `.nav-item` to sidebar with `onclick="showPage('#page-newname')"`
2. Add `<div class="page" id="page-newname">` to `.content`
3. Add chart init logic inside `showPage()` switch/if block
4. Update badge in `updateStatBadges()` if needed

### Add a new carrier to Page 8
```html
<tr>
  <td>Carrier Name</td><td>Type</td>
  <td><span class="badge-green">ACTIVE</span></td>
  <td class="mono">XXms</td><td>XX/hr</td>
  <td><span class="badge-green">●</span></td>
</tr>
```

### Add Aria knowledge
```javascript
// In AI_KNOWLEDGE.responses array:
{keys:['keyword1','keyword2'], fn:()=>`**Response Title**\n\nResponse content here.`}
```

---

*This file is read by Claude Code at session start. Keep it updated whenever major changes are made to ecc-business-os.html.*
