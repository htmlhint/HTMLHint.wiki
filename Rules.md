## Standard

* **tagname-lowercase**
    
    Tagname must be lowercase.
    
    good:
    
        <span><div>
        
    bad:
    
        <SPAN><BR>
    
* **attr-lowercase**

    Attribute name must be lowercase.
    
    good:
    
        <img src="test.png" alt="test">
        
    bad:
    
        <img SRC="test.png" ALT="test">
    
* **attr-value-double-quotes**

    Attribute value must closed by double quotes.
    
    good:
    
        <a href="" title="abc">
        
    bad:
    
        <a href='' title='abc'>
    
* **attr-value-not-empty**

    Attribute must set value.
    
    good:
    
        <input type="button" disabled="disabled">
        
    bad:
    
        <input type="button" disabled>
        
* **doctype-first**

    Doctype must be first.
    
    good:
    
        <!DOCTYPE HTML><html>
        
    bad:
    
        <!--comment--><!DOCTYPE HTML><html>
        
* **tag-pair**

    Tag must be paired.
    
    good:
    
        <ul><li></li></ul>
        
    bad:
    
        <ul><li></ul>
        <ul></li></ul>
        
* **tag-self-close**
    
    The empty tag must closed by self.
    
    good:
    
        <br />
        
    bad:
    
        <br>
        
* **spec-char-escape**

    Special characters must be escaped.
    
    good:
    
        <span>aaa&gt;bbb&lt;ccc</span>
        
    bad:
    
        <span>aaa>bbb<ccc</span>

## Performance

* **head-script-disabled**

    The script tag can not be used in head.
    
    good:
    
        <body><script type="text/javascript" src="test.js"></script></body>
        
    bad:
    
        <head><script type="text/javascript" src="test.js"></script></head>
        
## Accessibility

* **img-alt-require**

    Alt of img tag must be set value.
    
    good:
    
        <img src="test.png" alt="test">
        
    bad:
    
        <img src="test.png">
        
## Specification

* **doctype-html5**

    Doctype must be html5.
    
    good:
    
        <!DOCTYPE HTML><html>
        
* **id-class-value**
    
    Id and class value must meet some rules: underline, dash, hump.
    
    good:
    
        underline: <div id="aaa_bbb">
        dash: <div id="aaa-bbb">
        hump: <div id="aaaBbb">

        
* **style-disabled**

    Style tag can not be use.
    
    bad:
    
        <head><style type="text/css"></style></head>
        <body><style type="text/css"></style></body>
        