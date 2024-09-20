# CHANGELOG improvements

Towncrier: remove change log annoyances https://towncrier.readthedocs.io/en/stable/

# Workflow restructure

Could update workflow structure to split out publish and build steps. This would allow the code to be built before publishing and would allow for better nuance on the trigger for the publish steps as we could use the flexibility within `on: ` to use for wildcards of regex inputs.

![Possible_split_workflow_1](https://github.com/user-attachments/assets/6f60b981-32cd-43af-b43f-9ee8c94efa9b)

This should run as:
 - on push - run tests, docs and check build works
 - on tag matching to "*.*.*" (or chosen regex) - run tests, docs and check build works (via workflow_call) THEN run publishing steps
 - can manually trigger the workflow to run tests, docs and check build works (via workflow_dispatch)
 - can manually trigger the workflow to run tests, docs and check build works (via workflow_call) THEN run publishing steps (via workflow_dispatch)