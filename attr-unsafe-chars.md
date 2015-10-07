Rule ID: `attr-unsafe-chars`

Attribute value cant not use unsafe chars.

Level: `warning`

good:

    <li><a href="https://vimeo.com/album/1951235/video/56931059">Sud Web 2012</a></li>
    
bad:

    <li><a href="https://vimeo.com/album/1951235/video/56931059‎">Sud Web 2012</a></li>

Tip: The unsafe chars is in the tail of the href attribute.

config value:

1. true: enable rule
2. false: disable rule