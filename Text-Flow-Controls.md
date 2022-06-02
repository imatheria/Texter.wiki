Texter just displays text, including linefeeds(`[Return]`'s) and Tab's. A line consisting `---` marks a new page and it makes the given text fit on screen inside the given margins (default: 10%). Texter grabs the longest line in the given text, makes it fit inside the given margins on screen and then uses the resulting font-size for all the other lines. Even beyond pages seperated by `---`.

If you want texter to recalculate the font-size on a new page, you separate it by `----` instead by `---`.

By default, text is centered on screen. You may even use additional spaces at the beginning or end of a line to shift your text to left/right, or additional Linefeeds the beginning or end of a page to shift your text up and down. A more accurate way of doing this would be an align in style definitions. 

style- `{}`, image- `<>` and short-definitions `[]` may be placed anywhere between the text. So change whatever and wherever you want. But changing definitions like margin between words in the middle of a line may not give you the desired result. There still may be some bugs inside i didn't approach yet by combining the possibilities of the Texter engine. So let me know if you encounter weird results. 

Finally, with the word-separator `|` you can split a word into pieces making Texter regard every piece as a single word using arrow keys.

just throw `res|pec|tive` inside texter and see what it does when you press left & right arrow keys in performance.
