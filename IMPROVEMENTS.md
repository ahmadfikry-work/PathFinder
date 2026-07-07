# PathFinder improvements

This build was improved directly from the exported production files.

## What changed

- Quiz flow expanded from about 3 answered questions to a 5-step flow.
- Added 2 new refinement questions:
  - day-to-day work style
  - preferred work environment
- Added direct career-specific scoring keys, so answers can target careers such as `software_engineer`, `pilot`, `psychologist`, `civil_engineer`, etc.
- Updated the ranking formula to combine:
  - broad category score
  - direct career match score
  - matched-category bonus
  - stable tie-breaking
- Updated quiz progress from 3 steps to 5 steps.
- Updated homepage quiz time text from 3 minutes to 4–5 minutes.
- Added a "Key Subjects to Excel In" section to career results, showing 5-10 useful school subjects based on each career path.
- Removed the Perplexity inline-edit iframe helper script from `index.html` for a cleaner deployed build.

## Important note

This is still an edited production build. For long-term work, the clean React/Vite source would be better.


## Blank screen fix
Moved the embedded JavaScript to the end of the body so React mounts after `<div id="root"></div>` exists.
