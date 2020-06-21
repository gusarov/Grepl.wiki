## Default implicit arguments

grepl \<RegExPattern\> \<FileMask\>

```grepl Version=\d.\d.\d *.js```

## Patterns

Grepl RegEx uses .Net Core and you can find detailed [patterns documentation here](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference)

|Option|Effect|
|--|--|
|-e <RegEx>|Specify expression(s)|
|-f <FILE>|Load expression(s) from file|
|```--patterns-dir <DIR>```|Add directory to lookup expression files from. You can have multiple dirs, plus current dir, plus grepl binaries dir|
|```--var <NAME> <VALUE>```|define a variable for templates|

|Pattern|Example|
|--|--|
|Inline|<pre>grepl Version= *.csproj -r</pre>|
|Inline|```grepl -e Version= *.txt```|
|Two Inline|```grepl -e Version= -e FileVersion= *.txt```|
|Load from external File|```grepl -f my.rx *.txt```|
|Mixture|```grepl -e Version= -f my.rx *.txt```|
|Templated inline|```grepl (?'lib'),\sVersion= *.csproj -r --var lib System.Web```|
|Templated external|```grepl -f my.rx *.csproj -r --var lib System.Web```|

## File selectors

|Target|Example|
|--|--|
|Single file|<pre>grepl &lt;RegEx> <b>test.txt</b></pre>|
|Two files|```grepl <RegEx> test.txt test2.txt```|
|Multiple files in single directory|```grepl <RegEx> *.txt```
|Multiple files recursively|```grepl <RegEx> *.txt -r```|

## Replace specifiers

*__NOTE__: By default grepl does not saves changes! You can play around as long as you need and when you are ready, add --save to persist the cahnges*

|Option|Effect|
|--|--|
|-$ &lt;Replacement>|Specify a replacement for matched text|
|--save |Actually save changes. By default it works in preview mode (dry run)|


|Target|Example|
|--|--|
|Cat to Dog|``` grepl cat -$ dog *.html -r```|
