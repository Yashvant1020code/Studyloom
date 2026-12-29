# Studyloom

**[Open the study planner](https://yashvant1020code.github.io/Studyloom/)**

Plan a week of study, reuse your best days and track completed study time. No sign-in, dependencies or build step.

## First session

1. Keep the editable college evening example or select **Start empty**.
2. Pick a day and choose **Add task**. Set the subject, label colour, time, duration and notes. Repeat daily for a week or weekly for four weeks. Each copy can be edited separately.
3. Try **Templates** for exam revision or AI and coding. Save a day as your own template and apply it on another date. Matching tasks with the same subject, title and start time are skipped.
4. Use **Settings** to change the planner name, weekly hours, focus duration, first weekday and theme.
5. Start the timer and tick completed tasks. The weekly goal counts the planned minutes of checked tasks. Timer sessions are independent.

## Privacy and offline use

Your plan stays in local storage in the current browser profile. The app does not sync across devices. Clearing site data removes your plan. Closing the tab resets the timer.

For an offline copy, use **Code → Download ZIP**, extract the archive and open `index.html` in a modern browser. File storage varies by browser. The offline copy and hosted site use separate storage.

## Development

The HTML, CSS and JavaScript are in `index.html`. To serve locally with Python, run `python -m http.server 8000 --bind 127.0.0.1` in the project folder and visit http://127.0.0.1:8000.

Before committing changes, check the week boundary, add and complete tasks, save a template, reload the page and verify that the plan and theme persist.
