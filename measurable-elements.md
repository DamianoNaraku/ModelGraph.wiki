
***

# **.measurable** reserved HTML classes

helper [tool](https://jsfiddle.net/Naraku/gcuxvy2q/) for generating valid options.

Allows the element to move, resize, rotate(work in progress) with defined constraints while measuring the size, location, rotation with the possibility to store those values inside modelling attributes.
His behaviour is ruled by 3 macro categories of attributes
* `r_`[.]* specify jQueryUI's [resizable](https://jqueryui.com/resizable/) options.
* `d_`[.]* specify jQueryUI's [draggable](https://jqueryui.com/draggable/) options.
* `_`[.]* attributes are establishing the link between the logical model and his html view.
They all have a mix of javascript, _predefined variables_ and `$##templateVariables$` as attribute values.
The inner code will compute a single "return" value that is stored in a newly created variable with the same name without the `_` prefix.


`_`[.]* attributes are further classified by those categories:

*  `_constraint`[.]* are limiting the size or position of the .measurable element according to the logical model or the position/size of other html elements.
* `_rule`[.]* are establishing the link "html -> logic".
* `_dstyle`[.]* upon evaluation the result will be merged with the current `style` element, establishing the link "(logic OR htmlData) -> htmlStyle".
* `_export`[.]* are allowing to propagate the computed values to other elements by editing the target element's html or attribute.
* `_import`[.]* are establishing the link "logic -> html". **(obsolete, replaced by dstyle)**
* `_chain`[.]* allows to change the evaluation order of other attributes or evaluate special attributes placed on other elements not related with the current event.
* `_`[.]* elements not falling in previous categories are called "pseudo-variables", they will compute a value that can be read by other attributes without any direct interference with the html or the logical model.
Since the evaluation order matters, be careful to place attributes with dependencies only after all the attributes from which it is dependent and don't create circular references.

List of predefined variables:
> _width, height, positionRelX, positionRelY, positionAbsX, positionAbsY, relativeTargetSizeX, relativeTargetSizeY, relativeTargetSizeW, relativeTargetSizeH, absoluteTargetSizeX, absoluteTargetSizeY, absoluteTargetSizeW, absoluteTargetSizeH, a, attr, attrib, attributes_.
the last fours are all aliases for a list of custom html attributes that will be parsed following html orders and be used as variables.
This allows an attribute value to depend from another attribute computed value, making use of `_`'s pseudo-variables.
The **_absolute target_** is the size of the graph containing the element.

### Pseudo-variables example:
`_diameter="($##radiusAttributeName.radius$ + width/2) + ' meters'"` will create an attribute with a value like `diameter="36 meters"`.

### Uncategorized
* `relativeSelectorOf`[.]* specify a jquery selector to target at most 1 element that will be used as the **_relative target_** for the paired `_`[.]* attribute. If be omitted the absolute target is used as relative target too.


### `_rule`[.]*

Example: `_ruleRadius1="$##radiusAttributeName.values.0$ = [width/2]"`

Contains a rule for changing a modelling attribute value according to the GUI status of the element. the rule have a left and a right part separated by a `=` character.
The left part must be a variable, currently all variables in this context must end with `values`, and it is impossible for example to set the upperbound according to the gui position. Although it is easily implementable it is probably undesirable for anything other than `value`.

### `_import`[.]*

Example: `_import1="width = $##radiusAttributeName.values.0$[0] * 2"`

This is the reverse of `rule`[.]* and is used to update the html according to changes in the logical model.
this is not mandatory but highly suggested. If those attributes are missing the link between the graph and the logic will not be bi-directional and a change is made on the model through the propertyBar, the changes will not be graphically displayed. This is the only attribute type that will not be updated or processed at every change of the measurable element, instead it will be processed when a change occurred in the logical model, allowing the html graphical representation to be coherent with it.

The left part of the expression must be a predefined variable among `width, height, positionRelX, positionRelY, positionAbsX, positionAbsY`.

### `_export`[.]*

Example: `_export1="#DiameterWith[jQuerySelector="example"] = $##radiusAttributeName.values.0$[0] + a.radius"`

This allows to display in other target html elements the current status of the graphical or logical view of the model.
For example printing the current sizes on a different element that will act as a descriptor for the .measurable dynamical element.

The left part must be a JQuery selector extended with the custom "->AttributeName" selector.
If present it is allowed only at the end of the selector and will select an attribute. It allows to put the right side of the expression as the attribute value instead as the innerHTML of the targets.

Since the jquery selector will be applied to the whole document, it is often useful to prepend `$##id$` to limit the search scope at childrens of the html representing the current modelling element.

### `_dstyle`

Example: `_dstyle="max-width: $##varname$; flex-order:$##id$;"` OR  `_dstyle=" return 'max-width: ' + Math.pow($##varname$, 3) + ';'`

This is behaving like `import`[.]* with a different execution time.

The result of this variable evaluation will be merged (overriding intersecting values) with the current style attribute.

Considering the absoluteTarget as the root, every children node with a `_dstyle` attribute will be evaluated when any of the childrens `measurable` are being interacted.

This will allow for example to move 2 elements together as if they are one, or interact in more complex ways.
The content of the rule can be more than a simple string, in that case it will be evaluated in a sandboxed contest using eval().
Mind that if there are multiple statements, the final value will be the last statament executed, and the output should be a valid "style" string.

This is the only attribute that does not allow predefined variables such as `width, height, positionRelX, positionRelY, positionAbsX, positionAbsY`.


### `_constraint`[.]*

Example: `_constraint1="width >= 3 + relativeTargetSizeW / 2"`

This is behaving like `import`[.]* but allowing inequalities and with a different execution time. It is used to restrain the movements of the measurable element according to some formula, allowing for example to only move horizontally or in circles.

This is the only attribute category that is computed not only after the size changes but also during them.

The left part of the expression must be a predefined variable among `width, height, positionRelX, positionRelY, positionAbsX, positionAbsY`.

### `_chainFinal`[.]* and `_chain`[.]*

Example: see `_export`[.]*

Those commands have the same syntax as `_export`[.]*, if the target is an attribute it will force the attribute to be re-evaluated, if the target is an html element, it will force the re-evaluation of every oh his special attributes except for `_chain`[.]*'s

The only difference between `_chainFinal`[.]* and `_chain`[.]* is the execution time.

The main purpose for this attribute category is to avoid copy-pasting repeating rules common between different measurable elements, by using this you can write that rule once and referencing it using `_chain`[.]*'s.
If the value is targeting exactly a single attribute on a single html element, the result of the evaluation will be stored in the associated `chain`[.]* attribute without the `_` prefix, as is done with attribute variables.
This attribute can also be used to emulate an evaluation order change in other categories inside a common measurable html. For instance, `_constraint`[.]*'s are evaluated before `_dstyle`[.]\*'s, so `_dstyle` will override conflicting _constraint results.
Since chains are evaluated after all of them, you can target a `_constraint` with a `_chain` to re-evaluate it after the `_dstyle`.

***

This is a more complete example that shows the combined use of custom attributes and export attributes to emulate the behaviour of code variables and dinamically display his size:

`<circle class="measurable" pi="3.1416" _radius="width/2" _area="a.pi * Math.pow(a.radius, 2)" _export1="#$##id$_exportID_radius = a.radius" _export2="#$##id$_exportID_area[thisSelectorIs="moreComplex"] = a.area">`

  `    Circle description.`

  `    <br>Radius: <span id="$##id$_exportID_radius" />;`

  `    <br>Area: <span id="$##id$_exportID_area" thisSelectorIs="moreComplex" />`

`</circle>`

NB: this example is missing the css's for styling it as a real circle because it's not the focus of the example.


***


Currently unsupported operations:
* Keeping track of the movement pattern and setting up a variable not only according to the position of the measurable elements, but also according to the path used to get there.
For example if the constrained path is a circle, the element started at the leftmost point and is currently on the rightmost point, it's not possible to tell anymore if the measurable reached that point following the upper or the lower arc of the circle.
* Referencing more than 1 relative target. This limitation makes some task harder but achievables through absoluteTarget and some math.

Timing and parsing order of attributes:
<table>
<tr><td></td><th>Execution order</th><th>On refreshGUI</th><th>While changing</th><th>After changed</th></tr>
<tr><th>Pseudo variables</th><td>1°</td><td>&#10004;</td><td>-</td><td>&#10004;</td></tr>
<tr><th>_rule</th><td>2°</td><td>-</td><td>-</td><td>&#10004;</td></tr>
<tr><th>_export</th><td>3°</td><td>-</td><td>-</td><td>&#10004;</td></tr>
<tr><th>_chainFinal</th><td>4°</td><td>-</td><td>-</td><td>&#10004;</td></tr>
<tr><th>_constraint</th><td>1°</td><td>-</td><td>&#10004;</td><td>-</td></tr>
<tr><th>_dstyle</th><td>2°</td><td>&#10004;</td><td>&#10004;</td><td>-</td></tr>
<tr><th>_chain</th><td>3°</td><td>-</td><td>&#10004;</td><td>-</td></tr>
<tr><th>_import</th><td>3°</td><td>&#10004;</td><td>-</td><td>-</td></tr>
</table>

### Interaction with templates
Every template will be replaced when the html is loaded or refreshed by changing the model data, and once replaced they disappear, so they can only be computed once.
The only exception are templates within the `_`attributes, they will keep the template as a string and process it when a measurable event is fired, without actually replacing it.

### Hacks / Useful misusings.
* While the evaluated conditions are executed in a sandbox and all variables are gone after the execution, one could store the variables inside the `window` variable.

This behaviour is not intended nor recommended but it is currently the only way to keep track of the path followed (position history) by the elements.

The trick is to store an array somewhere inside `window` and push information such as `width` or `positionAbsX` by using the code evaluation of some '`_`' attribute fired when the element is moving.

### Issues / Bugs / Limitations
* `_constraint`[.]'s only allows first grade inequality for the explicit member (left side of the equation).

For example, the parabola equation `y = ax^2 + bx + c;` is only allowed by using y as the left parameter, and if you try to put the element outside the parabola, the X position will be left unchanged and the Y position will be dynamically adjusted according to X.

Since it is not possible to re-write the equation using X as left side, you cannot have a "vertical" parabola with auto-adjusting X position according to Y.

Elliptical paths are 2° grade on both axis and are not implementable at all.

* Using the combination of `position: relative; box-sizing: border-box;` with top or left border width > 0 on an element used as absoluteTarget or using `box-sizing: border-box;` with top or left border width > 0 on a RelativeTarget, or `position: relative; box-sizing: border-box;` may yeld a wrong measured value due to borders. A fix has been implemented but not tested in depth, it is still suggested to avoid this combination. Splitting the troublesome element into a bordered shell and a border-less 'target' content element will be safe while keeping the same visual result.


***
