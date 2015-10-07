Rule ID: `attr-no-duplication`

Attribute name can not been duplication.

Level: `error`

good:

    <img src="a.png" />
    
bad:

    <img src="a.png" src="b.png" />

config value:

1. true: enable rule
2. false: disable rule