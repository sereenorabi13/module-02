Magrathea Move Tracker


HOW TO USE IT
Double-click index.html to open it directly in any web browser without an internet connection. The top card shows a live countdown to the move on January 18, 2027 at 08:00 AM (5 weeks from December 14, 2026). Use the input field and "Add Task" button to add tasks, check the box next to a task to mark it complete and update the progress bar, and click "Delete" to remove a task. Your tasks and completion states are saved automatically in localStorage when you close and reopen the page.


WHAT I HAD TO ASK THE AI TO FIX
- Ensured everything (HTML, CSS, and JavaScript) stays inside a single standalone index.html file with zero external dependencies so it works offline on double-click.
- Adjusted the responsive layout on narrow mobile widths so the countdown boxes and task form stack cleanly without horizontal overflow.
- Added safe localStorage handling and empty-list state updates so the percentage progress bar resets cleanly when all tasks are deleted.