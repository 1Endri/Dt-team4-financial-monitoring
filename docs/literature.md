# FAUnance – Literature Summaries

One 3-line summary per paper (What / Found / For FAUnance). Full references and links are in the team brief, Section 3.
Due: **Sunday 29 Nov 2026**. Add your summary under your paper, then open a pull request.

Template:
```
### #X Author (Year)
- What: …
- Found: …
- For FAUnance: …
```

---

## A — Prior work

### #1 Christensen (1998)
- What: Reviews studies on the costs and benefits of Earned Value Management (EVM) in US Department of Defense contracts.
- Found: EVM typically costs 1% to 2% of total contract value (p. 379). In defense data, cumulative CPI rarely shifts by more than 0.10 after 20% project completion (pp. 377–381), though later work notes this does not always generalize to commercial projects.
- For FAUnance: Supports our business case: lightweight monitoring overhead is small compared to catching cost overruns early, before performance locks in.

### #2 Anbari (2003)
- What: Summarizes core EVM metrics (PV, EV, AC, CPI, SPI) and shows how to extend them to forecast final project cost (EAC) and schedule.
- Found: Comparing budget to actual spend alone cannot tell whether low spend is real savings or delayed work; tracking Earned Value alongside Planned Value is needed to see true cost performance.
- For FAUnance: Gives us the standard deterministic formulas for our backend, which we pair with EBITDA (Setyopurnomo et al., 2025) to connect site progress to project profit.

### #3 Kim, Wells & Duffey (2003)
- What: Studies what helps or blocks EVM adoption across different organizations, looking at system complexity, team setup, and management support.
- Found: EVM often fails when reporting creates heavy paperwork, when the work breakdown structure (WBS) does not match real site tasks, or when leadership does not back the process.
- For FAUnance: Guides our design to keep site data entry lightweight, align WBS packages with actual work on the ground, and focus on practical usability for site teams.

### #4 Herroelen, Van Dommelen & Demeulemeester (1997)
- What: Reviews project scheduling models that incorporate discounted cash flows and Net Present Value (NPV). It examines how project activities can be scheduled not only to meet deadlines but also to maximize financial value.
- Found: Project schedules should consider the timing of cash inflows and outflows, as this significantly affects NPV. A project completed faster is not always financially optimal if an alternative schedule creates higher economic value.
- For FAUnance: A financial monitoring system should not only report project costs but also support financially optimal decisions by considering the timing of cash inflows and outflows.

### #5 Görög (2009)
- What: Model-development study using selected earned value indicators to build a contractor cash-flow planning and control model across activities, time periods, and cumulative project performance, illustrated with an example relevant to lump-sum contracts (reviewed via publisher preview).
- Found: Traditional earned value analysis alone does not fully address contractor cash-flow control; pricing and margin forecasts should consider project costs, cash deficits, and associated financing costs.
- For FAUnance: Key prior work for indicator design, motivating us to display cost variance, project cash shortages (receipts, payments, and projected negative balances), and forecast margin separately rather than merging them into one metric (as a simpler cash view rather than reproducing the full model formulas, which were not accessible in the preview).

### #6 Willems & Vanhoucke (2015)
- What: Classification review of project control and earned value management articles across selected journals, categorizing studies along six dimensions (research problem, contribution, methodology, analysis, validation, and application) to identify trends and research gaps (reviewed via publisher preview).
- Found: Highlights four future research directions: accounting for project uncertainty, stronger validation with historical data or simulation, integrating time and cost with factors such as quality and sustainability, and developing and validating corrective-action procedures.
- For FAUnance: Frames our literature positioning (comparing what existing solutions monitor, forecast, validate, and act on) and motivates structured evaluation of our demo—testing calculation agreement, exception handling, and user tasks against current spreadsheets (noting that the review maps research gaps rather than providing empirical evidence for our specific product).

### #7 Hazır (2015)
- What: Literature review of analytical models and decision support systems (DSS) for project monitoring and control, focused on Earned Value Analysis.
- Found: EVA covers only time and cost and is mostly used to collect and display data; most project software lacks early-warning functions, and academic models rarely reach practice.
- For FAUnance: Supports our design: an early-warning, user-friendly tool integrated with existing software, with clear monitoring and intervention policies (= our decision-rights table) and variance graphs + tables in the UI.

### #8 Flyvbjerg, Holm & Buhl (2002)
- What: First statistically significant study of cost overruns, using 258 transport infrastructure projects (US$90bn, 20 countries, 1927–1998).
- Found: Costs were underestimated in 86% of projects (average +28%), with no improvement over 70 years; the authors attribute this to strategic misrepresentation, not honest error, and call for more transparency and accountability.
- For FAUnance: Cost overruns are a persistent, old problem, so early detection pays off; it also warns against "everything goes to plan" estimates, which supports showing best/worst-case ranges and traceable numbers.

## B — EBITDA critique

### #9 Bouwens, de Kok & Verriest (2019)
- What: Evaluates EBITDA as a performance measure and studies its use in 15,895 annual reports and 51,758 earnings releases of S&P 1500 firms (2005–2016).
- Found: EBITDA is not defined in GAAP/IFRS, ignores working capital and is usually the highest number (paints a "rosy picture"); firms that emphasize it tend to be smaller, more leveraged, more capital-intensive and less profitable.
- For FAUnance: We use EBITDA only as an internal project-control metric with one fixed definition (no adjustments), shown next to cash flow and working capital, never as the only number.

### #10 Rozenbaum (2019)
- What: Examines whether managers' focus on EBITDA, proxied by EBITDA disclosure in earnings announcements, is associated with capital overinvestment and excessive leverage.
- Found: Managers focused on EBITDA invest 0.4–1.5 percentage points of total assets more than industry peers; capital investment is 46% higher than in a matched sample. Their firms also show higher interest expense and leverage, while tax avoidance is not significantly different. The author notes that endogeneity cannot be fully ruled out.
- For FAUnance: - EBITDA can create incentives to overlook capital and financing costs. Use it as one internal project-control indicator, not as a standalone success measure; complement it with cash flow, investment costs and human review.

## C — Tool design

### #11 Yigitbasioglu & Velcu (2012)
- What: Multidisciplinary literature review of performance dashboards, visual perception, and Cognitive Fit Theory.
- Found: Effective dashboards pair universal visual clarity (single screen, high data-ink ratio, frugal color) with interactive flexibility—graphs work best for trend/spatial tasks, tables for complex accounting tasks, and drill-down bridges KPIs to raw data.
- For FAUnance: Defines our UI specification: uncluttered single-screen overview, interactive Chart ↔ Table toggle, and click-to-drill-down from Work Package EBITDA to site receipts and SAP POs.

### #12 Vasarhelyi, Alles & Kogan (2004)
- What: Conceptual framework defining Continuous Assurance (CA) and an 8-component Monitoring & Control (MC) middleware layer over ERP systems.
- Found: Real-time analytic monitoring—using continuity equations, data accuracy tagging, and dynamic reconciliation—shifts auditing from retrospective month-end checks to automated *audit-by-exception*, while keeping high-level judgments human-led.
- For FAUnance: Grounds our Two-Speed Reconciliation Engine (`ESTIMATED` daily site logs vs. `CONFIRMED` SAP invoices) and exception-based margin alert gates.

### #13 Parasuraman & Riley (1997)
- What: Theoretical and empirical human-factors synthesis examining human-automation interaction across four modes: Use, Misuse, Disuse, and Abuse.
- Found: High setup overhead blocks *Use*; opaque reliability breeds overreliance and automation bias (*Misuse*); low-base-rate false alarms cause alert fatigue (*Disuse*); removing human authority turns designer bugs into system failures (*Abuse*).
- For FAUnance: Shapes our Human-in-the-Loop (HITL) governance: calibrated likelihood alerts (anti-Disuse), transparent formula lineage & XAI narratives (anti-Misuse), and mandatory supervisor sign-off gates (anti-Abuse).

### #14 Raymond & Bergeron (2008)
- What: Empirical PLS-SEM survey (n=39 project managers) testing how Project Management Information Systems (PMIS) affect managerial work and project success.
- Found: Technical system quality (γ=0.09) and usage frequency (γ=0.00) have *no direct effect* on project success; success is driven indirectly through **Information Quality** (γ=0.83) improving managerial decisions (γ=0.40 → γ=0.84).
- For FAUnance: Justifies prioritizing deterministic, zero-hallucination accounting accuracy and timeliness over flashy features, while countering manual "bad news" reporting delays.

## D — Adoption & business value

### #15 Davis (1989)
- What: Introduces and validates the Technology Acceptance Model (TAM), focusing on how perceived usefulness and perceived ease of use influence user adoption of information systems.
- Found: Perceived usefulness is the strongest predictor of technology usage, while ease of use mainly affects adoption indirectly by increasing perceived usefulness.
- For FAUnance: Useful for designing dashboards and financial-monitoring tools that users will actually adopt by ensuring they clearly improve decision-making and are easy to use.

### #16 Umble, Haft & Umble (2003)
- What: Reviews ERP implementation challenges and identifies critical success factors, implementation steps, and software-selection procedures, supported by a real-world ERP case study.
- Found: Successful ERP projects depend on clear goals, top-management support, project management, training, data accuracy, and change management; failures are often caused by weak planning and organizational resistance.
- For FAUnance: Provides guidance for implementing integrated financial-monitoring platforms by emphasizing reliable data, stakeholder buy-in, process alignment, and user training.

### #17 Brynjolfsson & Hitt (2000)
- What: Review article summarizing case studies and firm-level econometric studies (mostly the authors' own and co-authors' work) on how IT investment relates to organizational change and productivity; the paper reports these results but does not run new analyses.
- Found: A substantial part of IT's value depends on complementary organizational changes (new processes, decentralized decision rights, skills, training); IT without them, or with only partial change, can even reduce productivity (MacroMed case; Brynjolfsson, Renshaw & Van Alstyne, 1997). Many benefits are intangible and appear only over longer periods. Evidence reported from the cited studies: IT's measured returns exceed its costs; benefits are 2–8x larger over multi-year horizons than in year one (Brynjolfsson & Hitt, 2000, working paper); $1 of IT capital goes with about $9 of intangible investment (Brynjolfsson & Yang, 1997); and firms combining high IT with decentralization are about 5% more productive (Bresnahan, Brynjolfsson & Hitt, 2000).
- For FAUnance: The dashboard should be introduced together with process changes. The team must define who reviews an alert, who approves corrective action, and what happens after approval. Training and implementation effort should be included in the business case. Success should be evaluated over several project cycles using both financial outcomes and intangible benefits such as earlier warnings, faster decisions and better source traceability.

### #18 Jensen & Meckling (1976)
- What: Theory paper combining agency, property-rights and finance theory to explain firms' ownership structure; it defines agency costs as monitoring costs + bonding costs + residual loss.
- Found: When managers do not bear the full consequences of their decisions, those decisions may not fully match owners' interests (e.g., perks, less effort, risk-shifting when debt is involved). Investors anticipate this, so the costs fall back on the firm and its owners. Monitoring, reporting, controls and incentives (e.g., audits, budget restrictions, incentive pay, voluntary accounting reports, covenants) can reduce these costs and are worthwhile up to the point where their marginal benefit equals their marginal cost, but they can never completely eliminate them.
- For FAUnance: Project managers can be viewed as agents who make financial decisions on behalf of senior management. The tool can reduce information asymmetry by making project costs, commitments, margins and forecasts traceable to source records. It supports monitoring through standardized reports, alerts, approval workflows and audit trails. It may also support bonding by requiring responsible users to comment on and approve important financial decisions. However, it should complement existing governance rather than replace managerial controls.
