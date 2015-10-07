Rule ID: `space-tab-mixed-disabled`

Spaces and tabs can not mixed in front of line.

Level: `warning`

good:

			<img src="tab.png" />
	          <img src="space.png" />
    
bad:

			 <img src="tab_before_space.png" />
	   	<img src="space_before_tab.png" />

Tip: github will replace tab to space, read md file to read raw code.

config value:

1. true: enable rule
2. false: disable rule