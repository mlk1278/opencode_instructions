---
description: 'Ship a bugfix end-to-end: investigate, fix, test, review, commit, done.'
---

Ship story $ARGUMENTS from the specified file.

1. Read the story file and identify the ONE story to ship.
2. Investigate the failing tests/issues described in the story. IMPORTANT: Update the story as you go with findings, attempted fixes, etc. Another agent should be able to resume where you left off. No need to be overly verbose, just jot down what you find.
3. Fix the issues. Do not blindly change the tests. Do not write spaghetti code. Thoroughly examine what the test's purpose is, as well as why it is failing. If you do change a test, you MUST justify it in the story document. The code reviewer will check for proper justification.
4. Update the story file when complete (mark status as done, check off tasks, add resolution notes to a new "Resolution Notes" section)
5. Run code-review-auditor before committing. Provide it the story information, any necessary justification for changing tests, and anything else perceived relevant.
6. Assess the auditor's feedback and determine what changes are necessary.
7. After implementing changes, rerun the relevant tests.
8. ONLY ONCE ALL TESTS PASS: Git commit the changes with format: `[story-id] fix: description`
