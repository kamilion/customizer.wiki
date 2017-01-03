Test markdown or supported syntax in this page.

[Markdown]
----------

[Markdown]: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

Relative links from Wiki

[`./../`](./../) ........... OK, relative link to https://github.com/clearkimura/Customizer

[`./..`](./..) ............. OK, same as above

[`../../`](../../) ......... Fail

[`/../../`](/../../) ....... Fail

Links to other pages from Wiki

[`./../issues`](./../issues) ........... relative link to https://github.com/clearkimura/Customizer/issues

[`./../milestones`](./../milestones) ... relative link to https://github.com/clearkimura/Customizer/milestones

[`./../pulse`](./../pulse) ............. relative link to https://github.com/clearkimura/Customizer/pulse


Syntax highlighting

```sh
# ```sh does syntax highlighting for Bash
declare -r TEST="Hello, world"
echo $TEST
```

Tables

```
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
```
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily.