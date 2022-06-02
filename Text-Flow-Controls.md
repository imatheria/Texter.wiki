Texter just displays text. It recognizes `[Return]`'s as linefeeds, `---` as new-page's and it makes the given text fit on screen inside the given margins (default: 10%). Texter grabs the longest line in the given text, makes it fit inside the given Marigns on screen and then uses the resulting font-size for all the other lines. Even beyond pages seperated by `---`.

If you want texter to recalculate the textsize on a new page, you separate it by `----` instead by `---`.

By default, text is centered on screen. You may use additional spaces at the beginning or end of a line to shift your text to left/right, or additional Linefeeds the beginning or end of a page to shift your text up and down. But setting align in style definitions is probably a better option. 

style- `{}`, image- `<>` and short-definitions `[]` may be placed anywhere between the text. So change whatever and wherever you want. But some definitions may stretch the Texter engine too far, resulting in undesired or weird results. There still may be some bugs inside i didn't approach yet.

Finally, with the word-separator `|` you can split a word into pieces making Texter regard every piece as a single word while using arrow keys.

just throw `res|pec|tive` inside texter and see what it does when you press left & right arrow keys in performance.
