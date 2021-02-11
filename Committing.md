## Contents
* [Writing efficient commit message](#writing-efficient-commit-message)
  * [Preface](#preface)
  * [Structure](#structure)
  * [Common objects and actions](#common-objects-and-actions)
  * [Examples](#examples)

## Writing efficient commit message

### Preface
How wonderful it is to get all necessary information about a commit by just taking a quick look at its message! It would be more wonderful if you already know which part of the message is carrying what kind of information! To accomplish this goad, we have defined a [structure](#structure) for commit messages; Then introduced some [commonly-used terms](#common-objects-and-actions) and finally given some [examples](#examples) of a an efficient commit message.

### Structure

Each line of a commit message should come with the following structure:

`Object action - Description`

* `Object` = Name of the file/portion the commit is about (in **PascalCase** case-format)
* `action` = Type of the action which has been done done on the `Object` (as **imperative** verb in **lowercase** case-format)
* `Detail` = Any other necessary information _(Optional)_

**Note:** According to the situation, you can choose one or more actions or objects. [See examples](#examples)

### Common objects and actions

#### Common objects
| Object | Address |
| --- | --- |
| `Translation` | `po` and `mo` files located in `languages` directory | 
| `RTL` | `rtl.css` file |
| `FontFamily` | Font files located in `assets/fonts` directory<br>`// Font Families` in `customizer.php` |
| `ColorScheme` | `// Color Scheme` in `customizer.php` and `header.php` |

**Tip:** Alternatively you are free to use file name in some cases. [See examples](#examples)

#### Common actions
| Action | Meaning |
| --- | --- |
| `add` | added |
| `remove` | removed (portion) |
| `delete` | deleted (file) |
| `modify` | changed some part |
| `change` | replaced with a new one |
| `fix` | resolved issue/error/deficiency |
| `rename` | changed file's name |
| `comment` | provided some comment |
### Examples
```
RTL modify
Translation add - fa_IR
```
```
FontFamily ColorScheme remove - Titillium Web and Cyan
```
```
style.css fix - Added browser support for transition properties
```