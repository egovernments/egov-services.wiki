### Story development checklist

1. Verify PMD violations are fixed.
2. Code and configuration changes pushed to master branch must be tested on Dev environment
 before story/task is marked as "development complete".
3. Inform devOps members if the story involves changes to configuration entries that 
would differ on environments.
4. Always rebase your local commits before pushing to master branch. GIT history should preferably be kept linear.
5. Ensure the Jenkins job goes green after commits have been checked in.
6. Code review has to be done with the tech lead before the story is marked as "development complete".
  
### Automated testing checklist

1. For tasks involving code changes ensure both negative and positive test cases are written.
2. Bug fixes must also include test cases.
3. Tests cases must be written before pushing code to master branch.
