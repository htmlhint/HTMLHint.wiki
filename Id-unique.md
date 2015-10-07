Rule ID: `id-unique`

Id must be unique.

Level: `error`

good:

    <div id="id1"></div><div id="id2"></div>
    
bad:

    <div id="id1"></div><div id="id1"></div>

config value:

1. true: enable rule
2. false: disable rule