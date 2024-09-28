# Contribution Workflow Guidelines

This page outlines the key guidelines for contributing to SWE-574 project, covering Pull Requests (PR), Commit Messages, and Branching Strategy.

## Branching Strategy

We follow a branching strategy with two main branches: main and develop. Feature, bugfix, and enhancement branches are created from develop, with completed work merged back into develop and eventually into main for our releases.

For development, the branch names are recommended to follow this format:

`<type>/<description>`

- **type**: The type of branch, which can be one of the following:
  - `feature` – New feature or enhancement.
  - `bugfix` – Fixing a bug.
  - `hotfix` – Situational - Urgent fix for a critical issue. (Can even be considered to merged to a stable branch for urgent fix. e.g. main)
  - `enhancement` – Improvement to existing features.
  
- **description**: A short description of the work being done on the branch.

### Examples:

- feature/private-public-communities
- bugfix/fix-get-endpoint-error
- hotfix/fix-database-authentication-error
- enhancement/user-page-improvement


## Commit Message Guidelines

When committing changes, please follow this format for consistency and clarity:

### Commit Message Format:

1. **Title** (Try to explain in 72 characters or less): A short summary of the change. This is a recommendation to increase readability. Write in the imperative mood, e.g., "Fix login bug" instead of "Fixed login bug."
   
2. **Body** (optional): A more detailed explanation of the changes. Use paragraphs and wrap the text at 72 characters.
   
3. **Bullets** (optional): You can also use hyphens(-) or asterisks(*) for bullet points, and indent these bullet points properly.

4. **References in Commit Messages** (optional): If your commit is related to an issue or ticket, reference it in the commit message header or body:

- **Header Example**: `[#123] Fix issue with profile page community displays`
- **Body Example**: `Fixes #123, #124`

### Example Commit Messages:

`Fix issue with profile page community displays`

`Resolve an issue where users could not display communities in their profile page. The bug was caused by an incorrect session handling process.`

`Updated session manager logic`  
`Refactored token validation`  
`Added tests for session handling`  
`Fixes #123`  

## Pull Request (PR) Rules

When submitting a pull request, follow these simple rules to ensure smooth collaboration:

1. **Clear Title**: Give your pull request a descriptive title that summarizes the work.
   
2. **Linked Issues**: Reference any related issues or tasks in the pull request description. For example, `#15` will automatically close the issue when the PR is merged.

3. **Small, Focused PRs**: Try to keep your pull requests small and focused on a single task or feature to make it easier to review.

4. **Add a Meaningful Description**: Provide a brief but meaningful description of the changes made. If applicable, you can also include screenshots to show the work done.

5. **Request Reviews**: Add the appropriate team members for code reviews to ensure the quality of the code. 
- 5.1 For merges to develop, at least one reviewer is required. For merges to main, at least two reviewers are required.

6. **Ensure All Checks Pass**: Make sure all automated tests and checks (if any) pass before requesting a merge.