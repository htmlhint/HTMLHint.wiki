You can learn how to use HTMLHint here.

## Install

1. In the Browser:

    Download: [https://raw.github.com/yaniswang/HTMLHint/master/lib/htmlhint.js](https://raw.github.com/yaniswang/HTMLHint/master/lib/htmlhint.js)

2. With Node:
````bash
$ npm install htmlhint -g
````

## How to use

Hint your html code:
````js
HTMLHint.verify(code, rules);
````

Read more about all rules: [Rules](Rules)

If rules is undefined, it will use default ruleset:
````json
{
    "tagname-lowercase": true,
    "attr-lowercase": true,
    "attr-value-double-quotes": true,
    "doctype-first": true,
    "tag-pair": true,
    "spec-char-escape": true,
    "id-unique": true,
    "src-not-empty": true,
    "attr-no-duplication": true
}
````

#### With Node:
````js
var HTMLHint  = require("htmlhint").HTMLHint;
var messages = HTMLHint.verify('<ul><li></ul>', {'tag-pair': true});
````
through the CLI:
   
1. **help**: `htmlhint -h`
2. **lint file**: `htmlhint test.html`
3. **lint directory**: `htmlhint test`
4. **lint cur directory**: `htmlhint`
5. **spec rule**: `htmlhint -r tag-pair,id-class-value=underline test.html`
6. **lint with config(default for .htmlhintrc)**: `htmlhint -c .htmlhintrc test.html`

#### In the browser:
````html
<script type="text/javascript" src="htmlhint.js"></script>
<script type="text/javascript">
    var messages = HTMLHint.verify('<ul><li></ul>', {'tag-pair': true});
</script>
````

## How to report bugs

You can create a [new issue](https://github.com/yaniswang/HTMLHint/issues/new) in GitHub and describe your problem or suggestion.