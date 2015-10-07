Rule ID: `alt-require`

Alt of img must be present and alt of area[href] and input[type=image] must be set value.

Level: `warning`

good:

    <img src="test.png" alt="test">
    <input type="image" alt="test">
    
bad:

    <img src="test.png">
    <input type="image">

config value:

1. true: enable rule
2. false: disable rule