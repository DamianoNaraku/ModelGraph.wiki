
***

## Customizing a vertex, reserved HTML classes.
### .measurable
helper [fiddle](https://jsfiddle.net/Naraku/gcuxvy2q/) for generating valid options.

Allows the element to move, resize, rotate with defined constraints while measuring the size, location, rotation with the possibility to store those values inside modelling attributes.

The **_absolute target_** is the size of the graph containing the element.

The behaviour is ruled by those attributes.
* `relativeRootSelectorOfrule`[.]* specify a jquery selector to target at most 1 element that will be used as the he **_relative target_** for the paired `rule`[.]* attribute. Can be omitted.
* `rule`[.]* example: `ruleRadius1="$##radiusAttributeName.value$ = width/2"`
> contains a rule for changing a modelling attribute value according to the GUI status of the element. the rule have a left and a right part separated by a `=` character.
The left part must be a variable, currently all variables in this context must end with `value`, and it is impossible for example to set the upperbound according to the gui position. Although it is easily implementable it is probably undesirable for anything other than `value`.
The right part can be any javascript code mixed with one of those predefined variables:
> * width, height, positionRelX, positionRelY, positionAbsX, positionAbsY, relativeTargetSizeX, relativeTargetSizeY, relativeTargetSizeW, relativeTargetSizeH, absoluteTargetSizeX, absoluteTargetSizeY, absoluteTargetSizeW, absoluteTargetSizeH.



***
