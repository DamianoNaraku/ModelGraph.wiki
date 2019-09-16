
***

## Customizing a vertex, reserved HTML classes.
### .measurable
helper [tool](https://jsfiddle.net/Naraku/gcuxvy2q/) for generating valid options.

Allows the element to move, resize, rotate with defined constraints while measuring the size, location, rotation with the possibility to store those values inside modelling attributes.

The **_absolute target_** is the size of the graph containing the element.

The behaviour is ruled by those attributes.
* `relativeRootSelectorOfrule`[.]* specify a jquery selector to target at most 1 element that will be used as the he **_relative target_** for the paired `rule`[.]* attribute. Can be omitted.
* `rule`[.]* example: `ruleRadius1="$##radiusAttributeName.value$ = width/2"`
> contains a rule for changing a modelling attribute value according to the GUI status of the element. the rule have a left and a right part separated by a `=` character.
The left part must be a variable, currently all variables in this context must end with `value`, and it is impossible for example to set the upperbound according to the gui position. Although it is easily implementable it is probably undesirable for anything other than `value`.
The right part can be any javascript code mixed with one of those predefined variables:
> * width, height, positionRelX, positionRelY, positionAbsX, positionAbsY, relativeTargetSizeX, relativeTargetSizeY, relativeTargetSizeW, relativeTargetSizeH, absoluteTargetSizeX, absoluteTargetSizeY, absoluteTargetSizeW, absoluteTargetSizeH, a, attr, attrib, attributes.

the last fours are all aliases for a list of custom html attributes that will be parsed following html orders and be used as variables.
for example this is a valid variable emulation flow that will dinamically display his size:

`<circle pi="3.1416" radius="width/2" area="a.pi * a.radius" export1="#exportID_radius = a.radius" export2=".exportID_area[thisSelectorIs="moreComplex"] = a.area">`

  `Circle description.`

  `<br>Radius: <span id="exportID_radius" />;`

  `<br>Area: <span class="exportID_area" thisSelectorIs="moreComplex" />`

`</circle>`

NB: this example is missing the css's for styling it as a real circle because it's not the focus of the example.


***
