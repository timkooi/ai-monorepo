Commit all staged and unstaged changes and push to the remote repository.

Instructions:
1. Run `git status` to see all changes
2. Run `git diff` to review what will be committed
3. Analyze the changes and create a clear, descriptive commit message that:
   - Has a concise subject line summarizing the change
   - Includes a body with bullet points if multiple things changed
4. Stage all relevant files (prefer specific files over `git add -A`)
5. Create the commit
6. Push to the current branch's upstream (use `git push -u origin <branch>` if no upstream is set)
7. Report the commit hash and confirm the push succeeded
