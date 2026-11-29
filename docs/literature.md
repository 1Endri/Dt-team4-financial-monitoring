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
- What:
- Found:
- For FAUnance:

### #2 Anbari (2003)
- What:
- Found:
- For FAUnance:

### #3 Kim, Wells & Duffey (2003)
- What:
- Found:
- For FAUnance:

### #4 Herroelen, Van Dommelen & Demeulemeester (1997)
- What:
- Found:
- For FAUnance:

### #5 Görög (2009)
- What:
- Found:
- For FAUnance:

### #6 Willems & Vanhoucke (2015)
- What:
- Found:
- For FAUnance:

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
- What:
- Found:
- For FAUnance:

### #12 Vasarhelyi, Alles & Kogan (2004)
- What:
- Found:
- For FAUnance:

### #13 Parasuraman & Riley (1997)
- What:
- Found:
- For FAUnance:

### #14 Raymond & Bergeron (2008)
- What:
- Found:
- For FAUnance:

## D — Adoption & business value

### #15 Davis (1989)
- What:
- Found:
- For FAUnance:

### #16 Umble, Haft & Umble (2003)
- What:
- Found:
- For FAUnance:

### #17 Brynjolfsson & Hitt (2000)
- What: Review article summarizing case studies and firm-level econometric studies (mostly the authors' own and co-authors' work) on how IT investment relates to organizational change and productivity; the paper reports these results but does not run new analyses.
- Found: Most of IT's value comes from complementary organizational changes (new processes, decentralized decision rights, skills, training); IT without them, or with only partial change, can even reduce productivity (MacroMed case; Brynjolfsson, Renshaw & Van Alstyne, 1997). In the cited studies, IT's measured returns exceed its costs, benefits are 2–8x larger over multi-year horizons than in year one (Brynjolfsson & Hitt, 2000, working paper), $1 of IT capital goes with about $9 of hidden intangible investment (Brynjolfsson & Yang, 1997), and firms combining high IT with decentralization are about 5% more productive (Bresnahan, Brynjolfsson & Hitt, 2000).
- For FAUnance: The tool alone will not create value. Roll it out together with process changes (decision-rights table, intervention policy, user training), budget for implementation effort rather than just software, and evaluate benefits over several project cycles and on intangible gains (earlier warnings, faster and better decisions), not only on short-term cost savings.

### #18 Jensen & Meckling (1976)
- What: Theory paper combining agency, property-rights and finance theory to explain firms' ownership structure; it defines agency costs as monitoring costs + bonding costs + residual loss.
- Found: When managers do not bear the full cost of their decisions, their actions diverge from owners' interests (perks, less effort, risk-shifting when debt is involved). Investors anticipate this, so the costs fall back on the firm and its owners. Monitoring and bonding (audits, budget restrictions, incentive pay, voluntary accounting reports, covenants) reduce agency costs and are worthwhile up to the point where their marginal benefit equals their marginal cost; agency costs can never be fully eliminated.
- For FAUnance: Project managers act as agents for management, so FAUnance is a low-cost monitoring and bonding mechanism. Traceable numbers, standardized reports and clear decision rights reduce information asymmetry; the tool should reuse existing data to keep monitoring costs low, and should not rely on a single number that agents can steer.
