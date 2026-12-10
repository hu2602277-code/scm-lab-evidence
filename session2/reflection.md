# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

Issues document the reason for a change and its acceptance criteria. Pull requests allow changes to be reviewed before merging into the main branch. In my repository, Pull Request #2 was linked to Issue #1 using Closes #1. This provides a traceable record of the change.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict occurred because branch-a and branch-b modified the same line in conflict-demo.md differently. I resolved it by selecting staging first and production after approval. Teams can reduce conflicts by communicating regularly, pulling recent changes and keeping branches small.

## Q3. What would be lost if people merged straight into main without a pull request?

Direct changes to main would remove opportunities for structured review and feedback. Errors could enter the main branch without proper verification. The connection between change requests, review discussions and implementation could also be lost.
