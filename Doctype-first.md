Rule ID: `doctype-first`

Doctype must be first.

Level: `error`

good:

    <!DOCTYPE HTML><html>
    
bad:

    <!--comment--><!DOCTYPE HTML><html>

config value:

1. true: enable rule
2. false: disable rule