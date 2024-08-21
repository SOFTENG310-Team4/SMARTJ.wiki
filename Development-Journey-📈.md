# SMARTJ Development

Throughout the development of SMARTJ, our team has encountered various challenges and learning opportunities. This section documents some of the key improvements and changes we've made to our development process.

## Early Challenges and Improvements

### 1. Commit Management

#### Initial Approach
In the early stages of our project, we didn't follow the best practices for commit management. Specifically:
- We initially pushed commits without squashing, leading to a cluttered commit history.
- Later, we attempted to squash commits manually and locally, which led to inconsistencies and potential conflicts.

#### Improvement
We recognized the importance of a clean and meaningful commit history. Our improved process now includes:
- Using GitHub's "Squash and merge" feature when merging pull requests.
- Ensuring that each merged feature or fix represents a single, well documented commit in the main branch.

### 2. Issue Tracking

#### Initial Approach
During the initial setup phase, particularly when setting up the React environment, we created code without associating it with specific issues in our project management system.

#### Improvement
We now ensure that all significant code changes, including setup and configuration updates, are associated with an issue. This practice:
- Improves traceability of changes
- Facilitates better project management and progress tracking
- Helps team members understand the context and purpose of each code change
`

### 3. Code Review

#### Initial Approach
Initially, our code review process was informal and lacked structure:
- Team members would comment directly on pull requests (PRs) without a formal review process.
- PRs were often merged (using squash and merge) after receiving comments, without a formal approval step.

#### Improvement
We discovered GitHub's built-in code review features and implemented a more thorough review process:
- Formal code reviews are now required for all PRs before merging.
- We've set up branch protection rules to enforce code review approvals.
- PRs can only be merged after receiving approval from at least one team member.
- The "squash and merge" strategy is still used, but only after formal approval.

## Moving Forward

As we continue to develop SMARTJ, we remain committed to:
- Continuously refining our development processes
- Maintaining clear documentation of our workflows
- Encouraging team members to suggest and implement improvements
- Regularly reviewing and updating our best practices
- Clear guidelines for code reviews