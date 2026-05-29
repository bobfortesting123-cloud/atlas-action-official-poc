PoC caller for HackerOne report #3760626.
The workflow forwards a workflow_dispatch input straight into the published
mongodb/atlas-github-action@v0.2.2. The caller contains no run: block, so any
command execution occurs inside the action's own Create Project step.
