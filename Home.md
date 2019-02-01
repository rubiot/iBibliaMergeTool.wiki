Welcome to the iBibliaMergeTool wiki!

![](https://github.com/rubiot/iBibliaMergeTool/blob/master/main-window-en.png)

This tool allows you to copy data from the **source project** to the **destination project**. You select what verses will be affected using the filter and you select what fields will be copied for each verse on the _"Fields to copy"_ section. Everytime you click  the button _"Merge projects!"_ the tool will find the affected range by applying the filter to both projects and, for each verse, copy the checked fields from the source to the destination project.

**Warning**: Always make a backup of your projects double-check your settings before clicking the "Merge projects!" button. If you get the source and destination wrong you can destroy your work.

## Filter syntax

The filter is used to select the range of books/chapters/verses that will be copied from the source project to the destination project. You have two types of filters.

### Simple filter (pattern matching)

This is the common syntax used to list files in most operating systems. There are only two special characters:

* **Asterisk** (*): matches any amount of characters;
* **Question mark** (?): matches a single character.

Here are some examples of filters you can used using this syntax:

* `Matthew*`: selects the whole book of Matthew.
* `? John*`: selects 1 John, 2 John and 3 John.
* `John 1:*`: selects the chapter 1 of the book of John. **Warning**: `John 1*` selects chapters 1 **and** 10 through 19 (any chapter number starting with `1`). Always put the `:` if you want to select a single chapter. And always test you filter before you make a merge.
* `John 3:16`: selects only the 16th verse of the 3rd chapter of John.

To copy several non-consecutive ranges using this mode you'll have to configure several filters and click the "Merge projects!" each time. But you can do that in a single pass using the next filter type.

### Advanced filter (regular expression)

This uses full-fedged Regular Expressions giving you much finer control. All features can be consulted [here](https://docs.microsoft.com/pt-br/dotnet/standard/base-types/regular-expression-language-quick-reference). Here are the last examples in this new syntax:

* `Matthew`: selects the whole book of Matthew.
* `. John`: selects 1 John, 2 John and 3 John.
* `John 1:`: selects the chapter 1 of the book of John. Warning: `John 1` selects the chapters 1 and 10 through 19. Always put the `:` if you want to select a single chapter. And always test you filter before you make a merge.
* `John 3:16`: selects only the 16th verse of the 3rd chapter of John.

And here are some new examples:

* `John (9|10|11):`: selects chapters 9 through 11 of the book of John.
* `Matthew|Mark|Luke|^John`: selects the 4 first New Testament books. The `^` before `John` is to avoid selecting also 1st, 2nd and 3rd John.
