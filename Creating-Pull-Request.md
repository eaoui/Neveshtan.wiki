Creating a pull request is the only way to contribute. This page provides steps to create a pull request, assuming either you are familiar with [Git basic commands](https://training.github.com/downloads/github-git-cheat-sheet/) or you are using an editor coming with a Git tool (for instance [VSCode](https://code.visualstudio.com/)):
1. Sign into your GitHub account.
2. Hit "Fork" button in the upper right corner of [the repository page](https://github.com/eaoui/Neveshtan/). This creates a copy of Neveshtan in your account.
3. [Clone](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) your fork. (If you need to execute the theme, clone it into `wp-content/themes/` in your local WordPress site directory.)
4. Checkout to your desired branch and create a new branch considering [Vincent Driessen's branching model](https://nvie.com/posts/a-successful-git-branching-model/). (simply, name fixes like `hotfix-*` and name other types of work anything, except `master`, `develop`, `release-*`, or `hotfix-*`)
5. Make changes and stage (add) them.
6. Commit staged changes with [a proper message](https://github.com/eaoui/Neveshtan/wiki/Writing-Commit-Messages).
7. Push commits.
8. Open your GitHub repository page and you will see a new banner. Hit the button "Compare and pull request".
9. Write a proper title (similar to commit message) and description, then hit "Create pull request" button.
10. Wait until we review and see if it's ready to be merged.

["Pull requests" page](https://github.com/eaoui/Neveshtan/pulls) is where you can find all of the pull requests and their detailed information.