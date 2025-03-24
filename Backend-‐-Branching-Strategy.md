This document outlines the branching strategy for the Coconut Backend project built with FastAPI.

## Branch Structure

- `dev` - Default branch where all development work is integrated
- Feature branches - For new features
- Fix branches - For bug fixes

## Workflow

### 1. Starting Work on a New Feature or Fix

Always start by ensuring your local `dev` branch is up to date:

```bash
# Checkout dev branch
git checkout dev

# Pull latest changes
git pull origin dev
```

### 2. Creating a New Branch

#### For Features:
```bash
git checkout -b feat/CCN-XXXX-[description-of-feature]
```

Example: `git checkout -b feat/CCN-0230-add-user-authentication`

#### For Fixes:
```bash
git checkout -b fix/CCN-XXXX-[description-of-fix]
```

Example: `git checkout -b fix/CCN-0225-resolve-login-timeout`

### 3. Commit Guidelines

When making commits, please follow these guidelines:

- Use present tense ("Add feature" not "Added feature")
- Be descriptive but concise
- Include the ticket number in the commit message
- Separate subject from body with a blank line
- Limit the subject line to 50 characters
- Wrap the body at 72 characters

Example:
```
feat: Add JWT token auth validation [CCN-XXXX]

- Implement token validation middleware
- Add token refresh endpoint
- Update authentication documentation
```

### 4. Creating a Pull Request

Once your changes are complete:

```bash
# Push your branch to remote
git push -u origin feat/CCN-XXXX-[description-of-feature]
```

Then:
1. Go to GitHub and create a Pull Request
2. Set the base branch to `dev`
3. Add a title and description that clearly explains the changes
4. Tag senior developers for review
5. Ensure there are no merge conflicts (resolve them locally if needed)
6. **Check the "Delete branch after merging" option** to automatically clean up the remote branch
7. Check the "Squash commits" option to combine all commits into a single, clean commit
8. Post the PR link in the [#dev-team](https://coconut-ipk6693.slack.com/archives/C08GC6KMCGL) channel with a reminder message

Example message for dev-team channel:
```
@senior-devs I've created a PR for the user authentication feature: [PR link]
Please review when you have a chance. Thanks!
```

### 5. After PR is Merged

The remote branch will be automatically deleted if you checked the option in step 4.6.

## Checklist for PRs

- [ ] Branch follows naming convention
- [ ] Code follows project standards
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Senior developers tagged
- [ ] "Delete branch after merging" option checked
- [ ] "Squash commits" option checked
- [ ] PR link shared in dev-team channel

## Contact

For questions about this workflow, please contact the [backend team lead](https://coconut-ipk6693.slack.com/team/U08GD6RH2RX)