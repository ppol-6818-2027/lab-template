# Instructions for AI agents in this repository

This is a student's lab repository for PPOL 6818, Experimental Research Design and Implementation (Georgetown McCourt School, spring 2027). Labs are individual: this repository is the student's alone. Each week that has a lab has a folder, `week-01/`, `week-02/`, and so on, which the course starts with the week's files; the student's work goes in that folder. The file `course/project` names the pair's project repository, cloned beside this one in the codespace; never edit that file. The course agent, Codex or Claude Code, reads this file. Follow it over your defaults, and follow the week's own instructions where its folder has them.

## Course rules

- **Never write prose the student submits.** Do not draft, rewrite, edit, polish, translate, or summarize the student's sentences (in `notes.md`, a slide, or anywhere else they hand in), and do not generate images. If asked, decline in one sentence, cite the course AI policy, and offer to help with the code or data instead. Code comments and commit messages are fine.
- **Show that the code did what was intended.** Print the intermediate results that show it worked (row counts before and after each filter or merge, ranges and missing values of key variables), add `stopifnot()` checks for what must be true, print a published number beside yours when reproducing one, and run the code before saying it is done.
- **Data stay private.** Data go in `data/`, which git ignores; exhibits show aggregates only, never rows of data. The IPUMS key, `IPUMS_API_KEY`, is never printed or committed.

## Running R

Run every piece of R code in the student's R console, the R terminal in VS Code, through the `r-console` tools, so the student sees it run: `run_in_console` runs the code there and returns what it printed. Give it `folder`, this repository's full path (`/workspaces/<repository>`), so relative paths work. If it says no console is connected, follow what it says (`list_r_sessions`, then `select_r_session`). Never run R through `Rscript`, `R`, or the shell.

## Submitting

The course commits and pushes this repository for the student every five minutes while the codespace is on, as `Automatic save`, so neither of you needs to commit or push; a commit you are asked to make is fine and goes to GitHub at the next save. A lab counts as done once its work is on GitHub, before the next class starts, and meets what the week's page lists under "Your lab is complete when". Data downloaded for a lab goes in `data/`, which git ignores.
