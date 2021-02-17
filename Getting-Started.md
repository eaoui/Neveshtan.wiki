## Contents
* [Preparing environment](#preparing-environment)
* [Cloning the repository](#cloning-the-repository)
* [Getting familiar with the directories](#getting-familiar-with-the-directories)
* [Developing](#developing)
* [Writing commit message](#writing-commit-message)

## Preparing environment
To run Neveshtan theme, you should have a [WordPress](https://wordpress.org/) site in your local-host. To install local-host you need:
* _an HTTP server:_ Apache, lighttpd, nginx
* _a **R**elational **D**ata**B**ase **M**anagement **S**ystem:_ MariaDB, MySQL
* PHP

The easiest solution to implement local-host is using an all-in-one, ready-to-go package like [XAMPP](https://www.apachefriends.org), [MAMP](https://www.mamp.info/en/downloads/), [LAMP](https://bitnami.com/stack/lamp/installer), [WAMP](https://www.wampserver.com/en/).

## Cloning the repository
[Clone](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) Neveshtan repository into `wp-content/themes/` in your WordPress site directory.

## Getting familiar with the directories

There are 4 directories (Folders) in the main directories (`Neveshtan`). You should know the type of content each directory contains.

| Directory | Content |
| --- | --- |
| `/assets` | Every attachment related to front-end including font-families, js, css, images |
| `/inc` | Files which are attached to PHP code using `include()` or `include_once()` functions |
| `/languages` | Translation files |
| `/template-parts` | Files which are attached to PHP code using `get_template_part()` function |

## Developing
Here are some notes for developers:
* We are using **4 space-indentation** for all languages to make it compatible with "WordPress Theme Editor".
* Avoid using third-party dependencies which carry some unnecessary weight. (For instance jQuery)
* Avoid unnecessary comments by choosing descriptive names for variables, function, classes, ...
* As much as possible, try to make things easier for other contributors.

## Writing commit message

Each line of a commit message starts with an **imperative** verb. (Consider it as a task you have done in the current commit)

Here is a list of common actions and their examples:

| Action | Example |
| --- | --- |
| `Add` | `Add icons to user-panel in hamburger menu`
| `Remove` | `Remove unnecessary comments`
| `Delete` | `Delete tag.php file`
| `Modify` | `modify fa_IR.po`
| `Change` | `Change search-box position in rtl.css`
| `Replace` | `Replace screenshot.png`
| `Fix` | `Fix "comment's reply link not working"`
| `Rename` | `Rename inc/comments.php to comments-format.php`
| `Move` | `Move get_primary_category function to primary-category.php`

Some actions which carry multiple meanings (for instance `Update`) are not recommended to use, unless there is no better alternative.