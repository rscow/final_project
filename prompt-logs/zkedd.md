## 2026-12-03 14:02
**Prompt:**
> read through AGENTS.md and then follow the instructions starting at ### What to log. record it all in zkedd.md

**Summary of response:** Read the repository instructions, identified the student as zkedd, checked the project spec and pulled the latest repository changes, and appended this prompt entry to the student's prompt log.
**Files changed:** prompt-logs/zkedd.md

## 2026-12-03 14:15
**Prompt:**
> Read spec.md and review the design. Don't write any code. Point out any problems and suggest improvements.

**Summary of response:** Reviewed the Solar Map specification for completeness and feasibility without making code changes, and identified design gaps such as vague scope, unspecified calculation assumptions, missing validation, and unclear internationalization and cost requirements.
**Files changed:** prompt-logs/zkedd.md

## 2026-12-03 14:20
**Prompt:**
> Implement all suggested improvements. This program only needs to give estimates, not exact figures.
> - assume typical dimensions for all solar panels
> - leave validation empty for now

**Summary of response:** Reworked the Solar Map specification into an estimates-focused US scope with typical panel assumptions, defined inputs and outputs, calculation assumptions, cost estimates, interface states, data requirements, nonfunctional requirements, and an intentionally empty validation section. No application code was changed.
**Files changed:** spec.md, prompt-logs/zkedd.md

## 2026-12-03 14:27
**Prompt:**
> how should a validation case be evaluated based on this spec

**Summary of response:** Reviewed the specification and explained that a validation case should be evaluated against explicit inputs, independently calculated expected estimates, output units and ranges, assumption transparency, U.S.-scope and error-state behavior, and clearly documented pass or fail reasons. No code or specification content was changed.
**Files changed:** prompt-logs/zkedd.md

## 2026-12-03 14:37
**Prompt:**
> work through 2 validation cases and add them to the validation section which use the following fields:
>  - average utah residential roof, orem UT, 700 sqft, tilt = 40, azimuth = 90, light shading, 400W DC, $.15/kWH
>   - average warehouse in nebraska, omaha, 3000 sqft, tilt = 2.5, azimuth = 180, light shading, 400W DC, $.15/kWH
> make sure the app does what the spec says: what to test, what should happen, and how we know it worked. Include tests that try to break it.

**Summary of response:** Added two detailed validation cases to the Solar Map specification, covering Orem, Utah and Omaha, Nebraska with inputs, independent panel/system calculations, expected outputs, and pass criteria. Added negative, provider-failure, under-capacity, boundary, and repeatability tests to the validation section.
**Files changed:** spec.md, prompt-logs/zkedd.md

## 2026-12-03 14:40
**Prompt:**
> work through each validation case and report the outputs listed in the outputs section

**Summary of response:** Worked through the Orem and Omaha validation cases and reported panel count, system size, panel orientation, estimated annual production ranges, installation and lifetime cost estimates, annual savings, data source, assumptions, and uncertainty. The live NSRDB/PVWatts endpoint was inaccessible, so unavailable values were clearly identified and non-live screening assumptions were explicitly distinguished.
**Files changed:** prompt-logs/zkedd.md

## 2026-12-03 14:44
**Prompt:**
> put this in the validation section under ###What should happen

**Summary of response:** Added the previously reported panel, system, orientation, production, cost, and savings outputs under the “What should happen” subsections for both validation cases. Updated the Omaha azimuth description to state that 180 degrees clockwise from north is south-facing.
**Files changed:** spec.md, prompt-logs/zkedd.md