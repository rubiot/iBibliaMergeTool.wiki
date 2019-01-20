Welcome to the iBibliaMergeTool wiki!

This is a tool to merge two different iBiblia projects into one. You choose one **source project**, from which data will be copied and one **destination project**, to which the data will be copied. Then you specify a filter that will be used to select the book/chapter/verse range that will be affected. You can test your filter to validate your range before clicking the "Merge projects!" button.

**Warning**: Always make a backup of your projects double-check your settings before clicking the "Merge projects!" button. If you get the source and destination wrong you can destroy your work.

## Filter syntax

The filter is used to select the range of books/chapters/verses that will be copied from the source project to the destination project. You have two types of filters.

### Simple filter (pattern matching)

This is the common syntax used to list files in most operating systems. There are only two special characters:

* **Asterisk** (*): matches any amount of characters;
* **Question mark** (?): matches a single character.

Here are some examples of filters you can used using this syntax:

* `Matthew*`: selects the whole book of Matthew. The pattern means _select all references that start with the text "Matthew", followed by any amount of characters_.
* `? John*`: selects 1 John, 2 John and 3 John. The pattern means _select all references that start with any character, the a space character, then the word "John", followed by any amount of characters_.
* `John 1:*`: selects the chapter 1 of the book of John. Warning: `John 1*` selects the chapters 1 and 10 through 19. Always put the `:` if you want to select a single chapter.
* `John 3:16`: selects only the 16th verse of the 3rd chapter of John.

To copy several non-consecutive ranges using this mode you'll have to configure several filters and click the "Merge projects!" each time. But you can do that in a single pass using the next filter type.

![](https://github.com/rubiot/iBibliaMergeTool/blob/master/main-window.png)