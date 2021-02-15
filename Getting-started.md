## Contents
* [Preparing environment](#preparing-environment)
* [Cloning the repository](#cloning-the-repository)
* [Writing commit message](#writing-commit-message)

## Preparing environment
To run Neveshtan theme, you should have a [WordPress](https://wordpress.org/) site in your local host. To install local host you need:
* a HTTP server: Apache, lighttpd, nginx
* an RDBMS (Relational Database Management System): MariaDB, MySQL
* PHP

The easiest solution to implement local host is using an all-in-one, ready-to-go package like [XAMPP](https://www.apachefriends.org).

## Cloning the repository
1. Go to `wp-content/themes/` in your WordPress site directory.
2. Create a new directory and name it: `Neveshtan`
3. [Clone](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) Neveshtan repository into the created directory

## Writing commit message

Each line of a commit message starts with an **imperative** verb. (Consider it as a task you have done in the current commit)

Here is a list of common actions with their meanings and examples:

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