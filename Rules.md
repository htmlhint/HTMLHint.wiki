## Standard

* Rule ID: `tagname-lowercase`
    
    Tagname must be lowercase.
    
    Level: `error`
    
    good:
    
        <span><div>
        
    bad:
    
        <SPAN><BR>
    
* Rule ID: `attr-lowercase`

    Attribute name must be lowercase.
    
    Level: `error`
    
    good:
    
        <img src="test.png" alt="test">
        
    bad:
    
        <img SRC="test.png" ALT="test">
    
* Rule ID: `attr-value-double-quotes`

    Attribute value must closed by double quotes.
    
    Level: `error`
    
    good:
    
        <a href="" title="abc">
        
    bad:
    
        <a href='' title='abc'>
    
* Rule ID: `attr-value-not-empty`

    Attribute must set value.
    
    Level: `warning`
    
    good:
    
        <input type="button" disabled="disabled">
        
    bad:
    
        <input type="button" disabled>
        
* Rule ID: `doctype-first`

    Doctype must be first.
    
    Level: `error`
    
    good:
    
        <!DOCTYPE HTML><html>
        
    bad:
    
        <!--comment--><!DOCTYPE HTML><html>
        
* Rule ID: `tag-pair`

    Tag must be paired.
    
    Level: `error`
    
    good:
    
        <ul><li></li></ul>
        
    bad:
    
        <ul><li></ul>
        <ul></li></ul>
        
* Rule ID: `tag-self-close`
    
    The empty tag must closed by self.
    
    Level: `warning`
    
    good:
    
        <br />
        
    bad:
    
        <br>
        
* Rule ID: `spec-char-escape`

    Special characters must be escaped.
    
    Level: `error`
    
    good:
    
        <span>aaa&gt;bbb&lt;ccc</span>
        
    bad:
    
        <span>aaa>bbb<ccc</span>

## Performance

* Rule ID: `head-script-disabled`

    The script tag can not be used in head.
    
    Level: `warning`
    
    good:
    
        <body><script type="text/javascript" src="test.js"></script></body>
        
    bad:
    
        <head><script type="text/javascript" src="test.js"></script></head>
        
## Accessibility

* Rule ID: `img-alt-require`

    Alt of img tag must be set value.
    
    Level: `warning`
    
    good:
    
        <img src="test.png" alt="test">
        
    bad:
    
        <img src="test.png">
        
## Specification

* Rule ID: `doctype-html5`

    Doctype must be html5.
    
    Level: `warning`
    
    good:
    
        <!DOCTYPE HTML><html>
        
* Rule ID: `id-class-value`
    
    Id and class value must meet some rules: underline, dash, hump.
    
    Level: `warning`
    
    good:
    
        underline: <div id="aaa_bbb">
        dash: <div id="aaa-bbb">
        hump: <div id="aaaBbb">

        
* Rule ID: `style-disabled`

    Style tag can not be use.
    
    Level: `warning`
    
    bad:
    
        <head><style type="text/css"></style></head>
        <body><style type="text/css"></style></body>
        