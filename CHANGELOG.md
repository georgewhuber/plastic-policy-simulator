# Changelog

## 2026.12.09: orders of magnitude, acknowledgments and AI disclosure
- **Clearer steps:**
  - The input and output headers are now larger and shorter: "Step 1 — Choose your laws" and "Step 2 — See what changes."
  - The details (assumption tags and the starting point) are behind a "How this works" link.
- **Live results bar:** a bar fixed at the bottom of the screen shows ocean plastic, CO₂, recycled, household cost and jobs, with the change from today, while you move the sliders. It includes a Pin button.
- **Compare bills:** "Pin this bill" saves up to three bills per state. A table in the outputs compares them with today's laws, covering:
  - ocean plastic, CO₂ and plastic recycled;
  - cost to households and jobs;
  - plastic waste per person, microplastics and sorting time;
  - the world's ocean.

  The table highlights the best value in each row and lists what is in each bill. Each bill has a Load button to bring it back and an ✕ to remove it. Pinned bills are remembered in the browser.
- **Clearer structure on the Simulator tab.** The lever column is headed "1 · INPUTS · Your bill" (the laws you choose) and the results "2 · OUTPUTS · What your bill changes". Controls that are not laws (for example, share of targets achieved, fuel switching, pyrolysis capacity, the ocean-leakage share) are marked "Assumption". The UN treaty choice is marked "World scenario".
- The "Today in [state]" summary moved into the inputs column as the starting point. The results show "Your bill: …" once a law is changed.
- "Scenarios" renamed "Example bills".
- **New slider in lever section 10:** the share of uncollected plastic that would otherwise reach the sea, from 1% to 20% (default 5% for high-leakage coastal cities; aid spread broadly reaches about a quarter of that). The cost of collection aid per tonne of ocean plastic changes in proportion.
- **Dump vs landfill costs** added to the Developing world tab: an open dump costs about $0.5–3 a tonne and a sanitary landfill about $3–15 in low- and middle-income countries, compared with $10–70 a tonne for collection.
- **Data gap 1** now covers how much uncollected and dumped plastic reaches the sea, including Jambeck et al. (2015) and the Motagua example.
- References 133–134.
- **New Developing world section, "Could we just pay people to pick up plastic?":** costs per tonne collected (collection aid, plastic credits, Indonesia's program paying fishers) versus per tonne kept out of the ocean, why collection can still be the better buy, and cautions about plastic credits. References 128–132.
- Acknowledgments: added Peter Ettridge, Senior Fellow – Core R&D, Amcor Flexibles.
- **New main result, "Plastic packaging recycled":** the share of plastic packaging made into new plastic, and the tonnes of new resin a year. It is shown in both the simple and full views.
  - The new resin is split into mechanical recycling and advanced recycling (pyrolysis). For pyrolysis, only the new polymer is counted, not the fuel.
  - When mass-balance accounting would let companies report more than is physically made, a line says so.
  - The change also appears in the summary sentence.
- **Recycled-content mandates explained:** with a mandate set, the recycling card shows the required recycled content and how much is imported. It explains that the recycled plastic does not have to come from the state, so a mandate alone does not raise the state's own recycling.
- **New story step, "Recycling is a hard business. More of it takes good laws.":**
  - California's PET reclaimers are struggling, with closures in 2025 and the state's $250-a-ton payments in 2026.
  - A chart compares today, a 50% mandate alone, and collection laws plus a content rule.
- References 126–127 (Waste Dive 2025; Resource Recycling 2026). They are added to the recycling card's sources and the data gap on buyers for recycled material.
- **Cost per tonne of ocean plastic avoided** is shown only to the nearest order of magnitude, as suggested by a reviewer from industry. The tonnes avoided are rough estimates, so exact figures overstated their precision. This applies to the story chart, the Scorecard, the programs-abroad table and card, and the bill brief. For example, river interceptors cost hundreds of dollars per tonne and a 25% packaging ban tens of millions. Cost per tonne of CO₂ is rounded to two significant figures.
- **Acknowledgments** added to "About this tool" and the README, starting with the CBE 562 students. Other people will be added as they give permission.
- **Use of AI** statement added: the simulator was built with the help of Claude (Anthropic).

## 2026.12.08 (update): sources and health
- **"Where does this number come from?"** on every result card and tile: how the number is calculated, the inputs and values used, and clickable sources. No AI is involved.
- New **Chemicals in plastics and health** section on the Learn tab:
  - more than 16,000 chemicals in plastics, about 4,200 of concern (PlastChem 2024);
  - about $249 billion of U.S. disease costs in 2018 from four chemical groups (Trasande et al. 2024);
  - why the simulator does not put a number on health effects.
- **Household sorting time** for Korea-style rules is now matched to Statistics Korea's 2019 Time Use Survey. That survey covers "separating and throwing out garbage" and points to about 20–30 minutes a week per household. The Korea-style total is now 28 minutes a week (16 today + 12), down from 44.
- **New data gap:** which chemicals are in packaging, and how much reaches people. The data gap on sorting time now includes the Korean survey.
- 3 vocabulary terms and references 120–125.

## 2026.12.08: clearer cost per tonne of ocean plastic
- The story step "For ocean plastic, money goes much further at the source" now shows the arithmetic behind the cost per tonne. For example, banning 25% of packaging costs about $484 million a year and keeps about 24 t a year out of California's ocean plastic, or about $20 million per tonne. It also explains why the number is so high. Thanks to a reader from industry for the report.
- The chart caption defines the measure (yearly cost ÷ tonnes kept out of the ocean; M = million).

## 2026.12.05: simple view and class feedback
Changes based on the CBE 562 in-class activity (December 3, 2026).
- **Simple view (new default):** the Simulator opens with the most common policies (packaging, bag and straw bans; deposits; producer responsibility; recycled content; plastic tax; storm-drain capture; scrap export ban) and the main results: the state's ocean plastic, CO₂, cost to households and waste-management jobs, next to plastic entering the world's ocean for scale. "Full" shows every policy and result, and the choice is remembered.
- The "Today" summary gives the state's share of plastic entering the world's ocean (California: 0.06%).
- **Plain-language summary** above the results, for example: "Your bill keeps 2 t of plastic a year out of the ocean and cuts CO₂ by 0.63 Mt a year; each household pays about $116 more a year."
- **Cost by policy:** the household cost card lists what each policy adds or saves on its own, the overlap between policies, and the extra sorting time (not counted in dollars).
- **Confidence in plain words:** "Well measured", "Fairly sure" and "Rough estimate" replace High, Medium and Low. Tap or click a rating to see why (works on phones).
- **Scenario descriptions:** a one-line explanation under the scenario buttons.
- **Fix:** the "Banned plastic is replaced by" boxes are greyed out when the ban is 0%.

## 2026.12.03 (update): reviewer comments from Charles
- Wording: "places without garbage collection" is now "places with underdeveloped waste collection systems" (The story, Simulator, Developing world).
- Wording: "Plastic is usually the cheapest packaging material."
- New **Plastic waste per person** result on the Simulator: kg per person and per household, with packaging, landfilled and recycled amounts.
- New panel on the Simulator, **Where the state's ocean plastic comes from**: each source (beverage containers, food packaging, film and bags, durable products, exported scrap, tire wear, laundry fibers), who makes or handles it, and how your bill changes it.
- Household costs now use each state's household size from the U.S. Census (CA 2.86, OR 2.43, CO 2.45, WI 2.35 people) instead of 2.9 for every state.
- 2 assumptions and reference 119.

## 2026.12.03 (update): UN plastics treaty
- New **UN treaty** tab: where the talks stand (as of December 3, 2026), a timeline from UNEA resolution 5/14 (2022) to INC-5.4 (March 2027), the main disputes (production, products and chemicals, voting, finance, health and scope, workers), and who stands where.
- OECD (2024) scenarios to 2040: no treaty, only rich countries act, a waste-management treaty, and a full life-cycle treaty.
- Calculator for a global fee on new (primary) plastic.
- New lever in section 10, **UN plastics treaty**, which shows the OECD projection in a world results card. It does not change the California results.
- 7 vocabulary terms, 1 assumption, 1 data gap, and references 103–118.

## 2026.12.03: Developing world tab
- New **Developing world** tab with George Huber's photo of plastic dumped in a field in Guatemala (2023).
- Key numbers on uncollected waste, open burning, open dumping and waste pickers.
- Why a 20-cent weekly collection fee matters, the Las Vacas–Motagua river example, and a comparison of open dumps with sanitary landfills.
- Waste pickers: how many there are, what they pick, their risks, and how they organize (IAWP, WIEGO, MNCR, ARB, SWaCH).
- Material from the CBE 562 course readings (Li et al. 2022; Understanding Plastics Recycling, chapter 7; the Landfills lecture) and a calculator for how much PET a waste picker must collect to earn a minimum wage.
- Policy section, discussion questions, 6 vocabulary terms and references 85–102.
- Four landfill photos by Craig H. Benson (UW–Madison): two U.S. open dumps from before RCRA and two modern engineered landfill photos (a geomembrane-lined cell and the working face), credited to him on the page.

## 2026.12.02 (update): license
- Added `LICENSE`: all rights reserved. Viewing, using, citing and linking to the site are allowed; copying, modifying or reusing the code or content needs written permission.
- Added a copyright line to the site footer.

## 2026.12.02 — first public release on GitHub Pages
- **Disclosure:** made by George W. Huber, Richard Antoine Professor of Chemical Engineering, University of Wisconsin–Madison. No federal or private funding.
- **Feedback:** a Send feedback form that emails the author with the subject tag `[PPS-FEEDBACK]`, the type, the section, the version and a scenario code. There are also "Send data for this gap" buttons on the Data gaps tab.
- **Plastic straw law lever** (section 1: Bans, bags and straws).
- **South Korea tab:** photos of an apartment recycling shed, a Korea vs California comparison, and Korea-style household sorting levers (section 9) with a household sorting-time result.
- **Recycling rate by material:** plastic, glass, aluminum, and paper and cardboard. This includes a Scorecard table that shows whether each law acts on supply or demand.
- **Microplastics:** laundry fibers and tire wear, now clearly labeled as microplastics.
- **Bio-based and compostable plastic levers,** and the Learn tab.
- **Data gaps tab,** and High, Medium and Low confidence ratings.
