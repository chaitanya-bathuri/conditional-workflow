# conditional_CI_workflow
conditional_CI_workflow: Always runs the build job for every push (any branch). Runs the test job only if BOTH conditions are true: The branch name starts with feature/ The build job completed successfully (success())
