# Graph Report - raw  (2026-08-15)

## Corpus Check
- Corpus is ~12,820 words - fits in a single context window. You may not need a graph.

## Summary
- 85 nodes · 89 edges · 11 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Bill Identity and Anatomy|Bill Identity and Anatomy]]
- [[_COMMUNITY_Chamber and Committee Procedure|Chamber and Committee Procedure]]
- [[_COMMUNITY_Resolution Types and Adoption|Resolution Types and Adoption]]
- [[_COMMUNITY_Crossover Conference and Enactment|Crossover Conference and Enactment]]
- [[_COMMUNITY_Public Participation and Conference|Public Participation and Conference]]
- [[_COMMUNITY_Referrals and Calendar Context|Referrals and Calendar Context]]
- [[_COMMUNITY_Pre-introduction and Drafting|Pre-introduction and Drafting]]
- [[_COMMUNITY_Senate Confirmation Process|Senate Confirmation Process]]
- [[_COMMUNITY_State Budget Cycle|State Budget Cycle]]
- [[_COMMUNITY_Confirmation Measure Types|Confirmation Measure Types]]
- [[_COMMUNITY_Final Decking and Governor Timeline|Final Decking and Governor Timeline]]

## God Nodes (most connected - your core abstractions)
1. `Bill` - 14 edges
2. `Committee referral` - 5 edges
3. `Public testimony` - 5 edges
4. `Resolution` - 5 edges
5. `Governor consideration` - 5 edges
6. `Committee report` - 4 edges
7. `Single chamber resolution` - 4 edges
8. `Concurrent resolution` - 4 edges
9. `Conditional legislative deadline context` - 4 edges
10. `Public hearing notice` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Bill` --begins_with--> `Bill introduction`  [EXTRACTED]
  raw/lrb_hawaii_gov_par_overview-of-the-legislative-process_a-bills-journey.md → raw/lrb_hawaii_gov_par_wp-content_uploads_sites_2_2026_01_Advocates-Guide-Part-1-Ove.pdf
- `Committee referral` --assigns_to--> `Legislative committee`  [EXTRACTED]
  raw/lrb_hawaii_gov_par_wp-content_uploads_sites_2_2026_01_Advocates-Guide-Part-1-Ove.pdf → raw/lrb_hawaii_gov_par_overview-of-the-legislative-process_committees-the-public-hea.md
- `Public confirmation hearing` --receives--> `Public testimony`  [EXTRACTED]
  raw/lrb_hawaii_gov_par_overview-of-the-legislative-process_advise-consent.md → raw/lrb_hawaii_gov_par_wp-content_uploads_sites_2_2026_01_Advocates-Guide-Part-1-Ove.pdf
- `Legislative idea` --must_be_introduced_as--> `Bill`  [EXTRACTED]
  raw/lrb_hawaii_gov_par_wp-content_uploads_sites_2_2026_01_Advocates-Guide-Part-1-Ove.pdf → raw/lrb_hawaii_gov_par_overview-of-the-legislative-process_a-bills-journey.md
- `Bill` --may_be--> `Bill proposing a constitutional amendment`  [EXTRACTED]
  raw/lrb_hawaii_gov_par_overview-of-the-legislative-process_a-bills-journey.md → raw/lrb_hawaii_gov_par_wp-content_uploads_sites_2_2026_01_Advocates-Guide-Part-1-Ove.pdf

## Hyperedges (group relationships)
- **Bill chamber lifecycle** — bill_introduction, first_reading, committee_referral, public_hearing, committee_report, second_reading, third_reading, crossover [EXTRACTED 1.00]
- **Resolution adoption paths** — resolution, single_chamber_resolution, concurrent_resolution, floor_vote [EXTRACTED 1.00]
- **Idea-to-introduction flow** — advocate_bill_idea, legislator_bill_introduction_authority, legislative_drafting_agencies, bill_draft, bill_introduction_period [EXTRACTED 1.00]
- **Resolution adoption flow** — resolution, committee_hearing, resolution_adoption, resolution_transmission [EXTRACTED 1.00]
- **Senate confirmation flow** — governor_nominee, jurisdictional_standing_committee, public_confirmation_hearing, committee_confirmation_recommendation, full_senate_confirmation_vote [EXTRACTED 1.00]

## Communities

### Community 0 - "Bill Identity and Anatomy"
Cohesion: 0.14
Nodes (14): Voter ballot question, Bill, Bill draft number, Legislative idea, Bill number, Bill purpose section, Bill sections, Bill title (+6 more)

### Community 1 - "Chamber and Committee Procedure"
Cohesion: 0.18
Nodes (11): Legislative committee, Committee decision making, Committee decision-making, Committee report, First Decking deadline, Floor session, Order of the Day, Public hearing (+3 more)

### Community 2 - "Resolution Types and Adoption"
Cohesion: 0.2
Nodes (11): Act of law, Concurrent resolution, Floor vote, House Concurrent Resolution (HCR) prefix, House Resolution (HR) prefix, Resolution, Resolution adoption, Resolution transmission to cited parties (+3 more)

### Community 3 - "Crossover Conference and Enactment"
Cohesion: 0.24
Nodes (10): Conference committee, Conference Draft, Crossover, Bill enactment, Final Reading, Governor consideration, Governor signature, Non-originating chamber process (+2 more)

### Community 4 - "Public Participation and Conference"
Cohesion: 0.2
Nodes (10): House and Senate conference committees, Committee hearing, Conference meeting, Conference process, Public observation of conference meetings, Differing House and Senate bill versions, Hearing notice, Public testimony (+2 more)

### Community 5 - "Referrals and Calendar Context"
Cohesion: 0.33
Nodes (7): Annual session calendar, Bill introduction, Committee referral, Conditional legislative deadline context, First Lateral deadline, First Reading, Subject matter committee

### Community 6 - "Pre-introduction and Drafting"
Cohesion: 0.33
Nodes (6): Advocate's idea for a bill, January 2026 Advocate's Guide context, Bill draft, Bill introduction period, Legislative drafting agencies, Legislator bill-introduction authority

### Community 7 - "Senate Confirmation Process"
Cohesion: 0.33
Nodes (6): Committee confirmation recommendation, Full Senate confirmation vote, Governor's nominee, Jurisdictional standing committee, Public confirmation hearing, Senate advise-and-consent role

### Community 8 - "State Budget Cycle"
Cohesion: 0.67
Nodes (4): Budget bill, Executive budget, Supplemental budget bill, Two-year fiscal period

### Community 9 - "Confirmation Measure Types"
Cohesion: 0.67
Nodes (3): Governor's Message (GM), Judiciary Communication (JC), Nomination subject to Senate confirmation

### Community 10 - "Final Decking and Governor Timeline"
Cohesion: 0.67
Nodes (3): Final decking, Governor's consideration of presented bills, 2026 Regular Session timeline context

## Knowledge Gaps
- **32 isolated node(s):** `Subject matter committee`, `Overview of the Legislative Process`, `Floor session`, `Legislative idea`, `Voter ballot question` (+27 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Bill` connect `Bill Identity and Anatomy` to `Resolution Types and Adoption`, `Referrals and Calendar Context`, `Pre-introduction and Drafting`?**
  _High betweenness centrality (0.476) - this node is a cross-community bridge._
- **Why does `Committee referral` connect `Referrals and Calendar Context` to `Chamber and Committee Procedure`?**
  _High betweenness centrality (0.353) - this node is a cross-community bridge._
- **Why does `Bill introduction` connect `Referrals and Calendar Context` to `Bill Identity and Anatomy`?**
  _High betweenness centrality (0.322) - this node is a cross-community bridge._
- **What connects `Subject matter committee`, `Overview of the Legislative Process`, `Floor session` to the rest of the system?**
  _32 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Bill Identity and Anatomy` be split into smaller, more focused modules?**
  _Cohesion score 0.14 - nodes in this community are weakly interconnected._