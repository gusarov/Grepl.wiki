## Default implicit arguments

grepl \<RegEx\> \<FileMask\>

```grepl Version=\d.\d.\d *.js```

## File selector

|Target|Example|
|--|--|
|Single file|<pre>grepl &lt;RegEx> <b>test.txt</b></pre>|
|Two files|```grepl <RegEx> test.txt test2.txt```|
|Multiple files in single directory|```grepl <RegEx> *.txt```
|Multiple files recursively|```grepl <RegEx> *.txt -r```|
