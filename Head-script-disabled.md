Rule ID: `head-script-disabled`

The script tag can not be used in head.

Level: `warning`

good:

    <body><script src="test.js"></script></body>
    
bad:

    <head><script src="test.js"></script></head>

config value:

1. true: enable rule
2. false: disable rule