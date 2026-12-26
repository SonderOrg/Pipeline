# Open issue to revisit before project completion

The user asked to be reminded during final review, handoff, or project completion if the following issue remains unresolved.

- The detector sometimes confuses `Installed CPU` with `Uninstalled CPU`, including incorrect predictions with higher confidence. This can make the task graph switch between installation steps.
- Revisit model training, dataset labels, and decision filters or conditions to improve reliability.
- One user-proposed option to evaluate is prioritizing an accepted `Installed` detection when it conflicts with an empty-slot detection, regardless of their relative confidence. This is an idea to evaluate, not an implemented or validated rule.
- When the user indicates they are finishing the project, check whether this issue was resolved and remind them if it is still open. Do not mark it resolved without evidence.
