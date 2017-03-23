### Story development checklist

1. Add necessary unit and integration tests.
2. Verify PMD violations are fixed.
3. Code and configuration changes pushed to master has to be tested on Dev environment
 before story/task is marked as "development complete".
4. Code review has to be done before the story is marked as "development complete".
5. Inform devOps members if the story involves changes to configuration entries that 
would differ on environments.
6. Always rebase your local commits before pushing to master. GIT history should preferably be linear.
  
### Automated testing checklist

1. For tasks involving code changes ensure both negative and positive test cases are written.
2. Bug fixes must also include test cases.

