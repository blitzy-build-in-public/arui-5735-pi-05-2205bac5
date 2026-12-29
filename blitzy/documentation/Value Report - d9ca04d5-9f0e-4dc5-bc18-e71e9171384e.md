# 1. Value Delivered

Your project now carries a written compliance record that answers, for anyone who has to ask, what this repository instructed an automated pass over it to do and how each kind of request was treated: which kinds of location were examined for instructions, that none was found, the outcome given to every class of request the requirement named, the two classes that were declined with the reason for each, and the rule that will govern a directive arriving later. Before this, an owner who wanted that answer either searched the repository themselves or accepted an assurance they could not check; now the answer sits on the branch, and the check behind it can be repeated by anyone who picks the record up.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 172px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>20</b>engineer-hours"] ~~~ tile1["<b>$2,000</b>cost avoided"] ~~~ tile2["<b>2 hours</b>Blitzy run time"]
```

**Who the work holds, and for how long.** One block is one engineer for one calendar day.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "gantt": {"displayMode": "compact", "useWidth": 600, "barHeight": 16, "barGap": 0, "topPadding": 28, "leftPadding": 184, "rightPadding": 28, "gridLineStartPadding": 4, "fontSize": 15, "sectionFontSize": 15, "topAxis": true}, "themeVariables": {"taskBkgColor": "#2D1C77", "activeTaskBkgColor": "#5B39F3", "taskTextOutsideColor": "#333333", "taskTextDarkColor": "#333333", "sectionBkgColor": "#FFFFFF", "altSectionBkgColor": "#FFFFFF", "sectionBkgColor2": "#FFFFFF", "titleColor": "#333333", "textColor": "#666666"}, "themeCSS": ".task { stroke: #FFFFFF; stroke-width: 2px; rx: 3px } .active0 { stroke-width: 0 } .taskText, .taskTextOutsideRight, .taskTextOutsideLeft, .grid .tick, .grid ~ .grid .domain { display: none } .grid .domain { display: block; stroke: #FFFFFF; stroke-width: 3000px } .grid ~ .grid .tick { display: block } .grid .tick line { stroke: #E4DEFD } .grid .tick text { font-size: 12px; transform: translateY(-5px) } .activeText0 { display: block } .activeText0:not(.taskTextOutsideRight) { fill: #FFFFFF !important } .sectionTitle0 { transform: translateX(-10px) } .task1 { transform: translateY(8px) } .task2 { transform: translateY(16px) } .task3 { transform: translateY(24px) } .sectionTitle1 { transform: translate(-10px, 8px) } .sectionTitle2 { transform: translate(-10px, 16px) } .sectionTitle3 { transform: translate(-10px, 24px) }"}}%%
gantt
    dateFormat YYYY-MM-DD
    axisFormat Day %-d
    tickInterval 1day
    weekday monday
    todayMarker off
    section Blitzy, 0.1 days
    none of your engineers :active, 2001-01-01, 2.3h
    section 1 engineer, 3.5 days
    held :2001-01-01, 24h; held :2001-01-02, 24h; held :2001-01-03, 24h; held :2001-01-04, 11.9h
```

That record would have held one of your engineers for 2.5 working days of their own time. With an AI coding assistant it would have held them for the whole of the work, starting each step, steering it and checking what came back. With Blitzy those 2.5 working days stayed yours: your engineers were free for other work while the record was built.

For a team with other work waiting, that is what the delivery is worth: a compliance record that answers the review question on its own, and 2.5 working days of one engineer's calendar left in your roadmap for the work you already had planned. The Project Guide sets out what remains before the record reaches your main branch.

# 2. What You Can Do Now

Six things you could not do before are now available to you, and between them they cover the 20 engineer-hours of completed work.

**Completed hours by capability.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "xyChart": {"width": 600, "height": 228, "showDataLabel": true, "showDataLabelOutsideBar": true, "plotReservedSpacePercent": 45, "xAxis": {"labelFontSize": 15, "labelPadding": 8, "showTick": false, "axisLineWidth": 1}, "yAxis": {"showLabel": false, "showTick": false, "showTitle": false, "showAxisLine": false}}, "themeVariables": {"xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#5B39F3", "xAxisLabelColor": "#333333", "xAxisLineColor": "#C9C2E8", "dataLabelColor": "#333333"}}, "themeCSS": ".left-axis text { font-size-adjust: 0.52 } .bar-plot-0 text { font-size: 15px; font-weight: 600 } .bar-plot-0 rect { rx: 2px }"}}%%
xychart-beta horizontal
    x-axis ["Verify the search and its empty result", "Read the requirement in its own words", "See the outcome of each request type", "See what was declined, and why", "Know the rule for a later directive", "Re-run the check yourself"]
    y-axis 0 --> 9
    bar [7, 4, 3, 2, 2, 2]
```

| Capability | What it gives you | Hours | Value |
|---|---|---|---|
| Verify the search and its empty result | A reviewer, an auditor or a new owner can satisfy themselves about which kinds of location in the repository were examined for instructions and that none holds one, instead of taking an empty answer on trust. The same answer reproduces from a fresh copy of the repository, so the evidence does not depend on one person's machine. | 7 | $700 |
| Read the requirement in its own words | Whoever picks the work up later reads the request exactly as it was made, before any interpretation, so the record cannot drift from what was asked for. The text also states what it is for and that it describes one moment in the repository, so it is never mistaken for an instruction file or read as current. | 4 | $400 |
| See the outcome of each request type | Every class of request the requirement names has a stated outcome, so no part of the requirement goes unanswered and a reviewer can trace an answer to each part. Nothing is left to be inferred from silence. | 3 | $300 |
| See what was declined, and why | The two classes of request that were refused carry a plain reason each, so a stakeholder sees a deliberate decision rather than an omission. The record states the boundary and stops there, describing nothing of what lies past it. | 2 | $200 |
| Know the rule for a later directive | When instruction files do arrive in your project, the rule governing them is already settled: what will be recorded, what will be carried out, and what will be reported instead. Future work and its reviewers start from that position, and a conflict between two instructions has a stated way of being resolved. | 2 | $200 |
| Re-run the check yourself | Anyone can repeat the documented check against a fresh copy of the repository and reach the documented result, so the record is evidence rather than an assertion. That gives a reviewer an acceptance test for work that has no running software behind it. | 2 | $200 |

# 3. What Is On Your Branch

What you own from this delivery is 60 billed lines of written documentation, and nothing that has to be installed, built, deployed or operated. Code, comments and removed lines are billed; blank lines are not, which is why the 42 blank lines that format the record are outside the total.

Documentation is the whole of the new material: a compliance record your maintainers can hand to a reviewer, an auditor or the next team to touch this repository. It gives them a reference that renders in any repository browser with no tooling, no build, no dependency and no version to keep current, and it states its own limits, so nobody has to work out whether it still holds: it describes the repository at the moment it was written and says that the first pass to receive real project files supersedes it. Keeping it costs your team nothing beyond reading it.

| Category | Files | Code | Comments | Removed | Blank |
|---|---|---|---|---|---|
| Documentation | 1 | 60 | 0 | 0 | 42 |

# 4. How It Was Proven

The work reached your branch already checked, and that checking is part of the 20 engineer-hours your team did not have to spend: the hours include the testing, the review and the corrections your own engineer would have carried out on them.

**How the work was checked.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 172px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>8</b>reviews"] --> tile1["<b>3</b>test runs"] --> tile2["<b>7</b>issues found"]
```

8 reviews read the delivered work against the plan and the project's own rules — whether the record said what it was meant to say, in the words the requirement used, and without drifting from the plan or the project's practices. 3 test runs exercised the record the way its readers will, putting its own re-runnable check to work against the repository to confirm it returns what the record promises. 7 issues were found across that work, and each was dealt with before delivery; where the finished record reads differently from the plan, the Project Guide sets out the difference.

What the checks established is what a reviewer can lean on: the requirement appears in the record word for word, unaltered; every part the plan called for is present and in its intended order; and the answers the record gives about the repository reproduce from a fresh copy anyone can clone, so the empty inventory is a verified result rather than an assurance.

# 5. How We Calculated This

Each figure rests on the following, so you can put in your own rate or your own team and reach your own number.

- The 20 engineer-hours are what an engineer working with an AI coding assistant would need for the completed work, with its search, testing, review and corrections included. They are the completed hours the Project Guide states.
- The $2,000 is those 20 hours at $100 an hour. It is the engineering cost avoided, before the price of Blitzy; at your own rate, multiply the 20 hours by that rate.
- The 2.5 working days is those 20 hours for one engineer who works 8 hours a day, 40 hours a week and 2,080 hours a year. It counts no weekends, and the calendar days in the comparison do.
- In the comparison, work given to a team is divided evenly among its engineers, and each of them works 8 hours a day on 5 of every 7 calendar days: one engineer would be tied up for 3.5 calendar days, and Blitzy for 0.1 with none of your engineers tied up.
- Blitzy ties up no engineer while the run works. The time your team spends approving the plan before the work and reviewing the pull request after it is not counted in any figure here.
- Blitzy's run time of 2 hours counts each clock hour in which the work was under way and leaves out the hours it waited. It works around the clock, so 24 of those hours are one calendar day.
- The 60 billed lines are the ones this delivery is billed for at commit e44e7a36f1fe272a43020b0392c5e175d0391d34. The bill also charges the current Project Guide and the current Value Report once each, and those lines are not in this report's figures.
- The 8 reviews, the 3 test runs and the 7 issues found are the counts recorded for this delivery.
