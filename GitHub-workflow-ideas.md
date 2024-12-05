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

## Artifacts

Since we need to use the build output for the publishing step, we would need to find some way to store the build output and one way is via creation of [artifacts](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow) (e.g. [Github actions share workspace/artifacts between jobs?](https://stackoverflow.com/questions/57498605/github-actions-share-workspace-artifacts-between-jobs)). This artifact would then need to be used in the publish steps (and we'd need to think about deleting the artifacts as well after publishing).

An alternative could be to split out the steps further to make the build job separate (e.g. create a "build.yml" with "build_pypi" and "build_conda" job) and incorporate just the necessary lines to build into "publish.yml". In that way "publish.yml" wouldn't need to rely on the build job output and could just recreate this itself.
