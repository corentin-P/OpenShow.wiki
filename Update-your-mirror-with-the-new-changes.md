1. Clone this repository
2. Switch to a new branch on this repository
```bash
git switch -c <new_branch_name>
```
3. Add upstream to YOUR repository
```bash
git remote add upstream <https or ssh to YOUR repository>
```
4. Check that upstream has been added
```bash
git remote -v
```
5. Fetch upstream
```bash
git fetch upstream
```
6. Add upstream to branch
```bash
git branch -u upstream/<main_branch_of_your_repository>
```
7. Pull changes
```bash
git config pull.rebase <true(rebase) or false(merge)>
git pull
```
8. Continue the rebase until it's finished & resolve conflicts
9. Push on upstream (it will be pushed on YOUR repository)
```bash
git push upstream HEAD
```
