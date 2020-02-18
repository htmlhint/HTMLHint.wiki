The following rules are available to be defined in your configurations.
|ruleid|description|
|-----------------------|-----------|
|[alt-require](../Alt-require)|The alt attribute of an <img> element must be present and alt attribute of area[href] and input[type=image] must have a value.|
|[attr-lowercase](../attr-lowercase)|All attribute names must be in lowercase.|
|[attr-no-duplication](../attr-no-duplication)|Elements cannot have duplicate attributes.|
|[attr-unsafe-chars](../attr-unsafe-chars)|Attribute values cannot contain unsafe chars.|
|[attr-value-double-quotes](../attr-value-double-quotes)|Attribute values must be in double quotes.|
|[attr-value-not-empty](../attr-value-not-empty)|All attributes must have values.|
|[csslint](../csslint)|Scan css with csslint.|
|[doctype-first](../doctype-first)|Doctype must be declared first.|
|[doctype-html5](../doctype-html5)|Invalid doctype. Use: "<!DOCTYPE html>"|
|[empty-tag-not-self-closed](../empty-tag-not-self-closed)|The empty tag should not be closed by self.|
|[head-script-disabled](../head-script-disabled)|The <script> tag cannot be used in a <head> tag.|
|[href-abs-or-rel](../href-abs-or-rel)|An href attribute must be either absolute or relative.|
|[id-class-ad-disabled](../id-class-ad-disabled)|The id and class attributes cannot use the ad keyword, it will be blocked by adblock software.|
|[id-class-value](../id-class-value)|The id and class attribute values must meet the specified rules.|
|[id-unique](../id-unique)|The value of id attributes must be unique.|
|[inline-script-disabled](../inline-script-disabled)|Inline script cannot be use.|
|[inline-style-disabled](../inline-style-disabled)|Inline style cannot be use.|
|[jshint](../jshint)|Scan script with jshint.|
|[space-tab-mixed-disabled](../space-tab-mixed-disabled)|Do not mix tabs and spaces for indentation.|
|[spec-char-escape](../spec-char-escape)|Special characters must be escaped.|
|[src-not-empty](../src-not-empty)|The src attribute of an img(script,link) must have a value.|
|[style-disabled](../style-disabled)|<style> tags cannot be used.|
|[tag-pair](../tag-pair)|Tag must be paired.|
|[tag-self-close](../tag-self-close)|Empty tags must be self closed.|
|[tagname-lowercase](../tagname-lowercase)|All html element names must be in lowercase.|
|[title-require](../title-require)|<title> must be present in <head> tag.|

```json
{
  "tagname-lowercase": true,
  "attr-lowercase": true,
  "attr-value-double-quotes": true,
  "attr-value-not-empty": false,
  "attr-no-duplication": true,
  "doctype-first": true,
  "tag-pair": true,
  "empty-tag-not-self-closed": true,
  "spec-char-escape": true,
  "id-unique": true,
  "src-not-empty": true,
  "title-require": true,
  "alt-require": true,
  "doctype-html5": true,
  "id-class-value": "dash",
  "style-disabled": false,
  "inline-style-disabled": false,
  "inline-script-disabled": false,
  "space-tab-mixed-disabled": "space",
  "id-class-ad-disabled": false,
  "href-abs-or-rel": false,
  "attr-unsafe-chars": true,
  "head-script-disabled": true
}
```
