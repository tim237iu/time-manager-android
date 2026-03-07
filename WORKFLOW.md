# Development Workflow Guide

This document outlines the daily development workflow for the **time-manager-android** project. Developers are encouraged to follow this guide closely to ensure a smooth and efficient development process.

## 1. Creating Features
- **Branching**: Every new feature should be developed in its own branch. Use the following naming convention for branches:
  - Feature branches: `feature/feature-name`
  - Example: `feature/user-authentication`
- **Creating a Branch**:
  1. Pull the latest changes from the `main` branch.
  2. Create a new branch based on the latest `main`:  
     `git checkout -b feature/feature-name`

## 2. Commit Conventions
- **Commit Messages**: Use clear and descriptive commit messages. Follow the format:
  - `type(scope): subject`
  - Types can include: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
  - Example: `feat(auth): add user login functionality`
- **Best Practices**:
  - Make commits that encapsulate a single purpose.
  - Keep commit messages concise but informative.

## 3. Pull Requests
- **Creating a Pull Request**: Once the feature is complete and pushed to the repository:
  1. Go to the **Pull Requests** section in GitHub.
  2. Click on **New Pull Request**.
  3. Compare your feature branch with `main`.
  4. Provide a clear PR description and link any relevant issues.

- **Review Process**: After creating the pull request:
  - Request reviews from designated reviewers.
  - Address any feedback in a timely manner.
  - Make sure all checks pass before merging.

## 4. Code Review
- **Review Guidelines**:
  - Ensure code adheres to the project’s coding standards.
  - Look for potential bugs or performance issues.
  - Verify that the feature works as intended.

- **Approval**: Once you are satisfied with the code, approve the pull request. If changes are required, leave constructive comments for the author.

## 5. Release Process
- **Preparing for Release**:
  - Once features are merged into the `main` branch, ensure they are tested in the staging environment.
  - Update the version number in the project files if needed.
  - Create a release note summarizing the changes.

- **Tagging a Release**:
  - Use `git tag -a vX.X.X -m "Release version X.X.X"` to tag the release in Git.
  - Push tags to the remote: `git push origin --tags`

- **Deploying**: Follow the deployment procedure outlined in the project’s documentation.

## Conclusion
Following this guide will help maintain a consistent and efficient workflow within the team, improving collaboration and the quality of the codebase.