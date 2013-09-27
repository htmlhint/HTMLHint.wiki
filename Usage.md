You can learn how to use HTMLHint here.

Install
===================

1. With Browser

    Download: [https://raw.github.com/yaniswang/HTMLHint/master/lib/htmlhint.js](https://raw.github.com/yaniswang/HTMLHint/master/lib/htmlhint.js)

2. With Nodejs

        npm install htmlhint -g

How to use
===================

Hint your html code:

    HTMLHint.verify(code, rules);

Read more about all rules: [Rules](Rules)

If rules is undefined, it will use default ruleset:

    {
        'tagname-lowercase': true,
        'attr-lowercase': true,
        'attr-value-double-quotes': true,
        'doctype-first': true,
        'tag-pair': true,
        'spec-char-escape': true,
        'id-unique': true,
        'src-not-empty': true
    }

1. With nodejs

        var HTMLHint  = require("htmlhint").HTMLHint;
        var messages = HTMLHint.verify('<ul><li></ul>', {'tag-pair': true});

    in cli:
    
        help: htmlhint -h
        lint file: htmlhint test.html
        lint directory: htmlhint test
        lint cur directory: htmlhint
        spec rule: htmlhint -r tag-pair,id-class-value=underline test.html
        lint with config(default for .htmlhintrc): htmlhint -c .htmlhintrc test.html

2. With browser

        <script type="text/javascript" src="htmlhint.js"></script>
        <script type="text/javascript">
            var messages = HTMLHint.verify('<ul><li></ul>', {'tag-pair': true});
        </script>

How to reporting bug
=======================

You can create a [new issue](https://github.com/yaniswang/HTMLHint/issues/new) in github and describe your problem or suggestion.