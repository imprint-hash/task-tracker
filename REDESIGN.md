# Week 2 Redesign

## What I changed and why

- **Moved the styles out of App.jsx.** All the inline `style={{ }}` code now lives in `App.css`. This makes the styling easier to find and change in one place.
- **Font:** I changed Times New Roman to **Inter**. It's easier to read on screens and looks cleaner for an app.
- **Colours:** our group picked purple and gold, with red kept for delete.
  - Purple for the main buttons and the title
  - Gold for the filter that's selected, so you can see which one you're on
  - Red for Delete, so it stands out as the dangerous button
  - I saved the colours as variables (`--purple`, `--gold`, `--red`) at the top of App.css, so I only type each colour once
- **Spacing:** I only used 4, 8, 16, 24 and 32px. Small gaps for things that belong together, bigger gaps between sections. Before, everything was squashed together.
- **Layout:** the page is now centred instead of stuck on the left. I kept it at 900px wide instead of 600px, because the table has 5 columns and looked squashed at 600.
- **Table:** I removed the old 3D grey borders, used thin light lines, added more padding in the cells, and gave the header row a light purple background.

## AI tools and prompts I used

- **Tool:** [claude] to move the styles. 
- **Prompt:**
  > "Move all inline styles in this App.jsx into App.css, including the table's border and cellPadding attributes. For styles that depend on state (filter bold, done line-through, priority colour), keep the condition in JSX but switch a className instead. Add `import './App.css'`. Don't change any logic or how it looks. Show both full files."

## How I checked the AI's code

- Searched App.jsx with Ctrl + F to make sure no `style={{` was left
- Checked that `import "./App.css"` was added at the top
- Checked that every class in the JSX also existed in the CSS
- Made sure the functions and `useState` didn't change, only the style lines
- Tested the app after every change: add, edit, complete, delete and filter tasks. I also checked done tasks are crossed out and the priority colours still show.

## One thing AI got wrong

To copy the old table look, the AI used `outset` and `inset` borders. These are old 3D-style borders that don't fit a modern design, so I replaced them with simple `solid` lines in our border colour.

## Mistakes I made and fixed

- I left extra quotes in the font line (`""Inter"`). The page showed an "Unclosed string" error pointing at line 31, but the real mistake was on line 13. I learned that the error line isn't always where the mistake is.
- I put my `form, p` spacing rule inside the `.task-table` rule by accident, so it did nothing. I moved it outside.
- I used CSS's built-in `purple` instead of our group's purple. I changed it to `var(--purple)`.
- After I added padding to the page, the 900px table stuck out on the right. I changed it to `width: 100%`.
- I wrote two border styles in one line (`outset solid`), which made the browser ignore it. I kept only `solid`.

## Extra thing I noticed

The app lets you add a task with no name, a made-up priority like "urgent!!", and a due date like "not-a-date". It doesn't check what you type. I'd like to fix this next.
