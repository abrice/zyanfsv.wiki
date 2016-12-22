# Schema
A [schema] is a JSON object that has an array of nodes that describe what will be drawn. 

        {nodes: []}

Other key/values can be included in the JSON object but are ignored. For example: 

        {description: "A useful description of the schema",
         nodes: []}`


# Nodes
An array of nodes that make up the schema. Each node is specified using the following properties:

* id: a unique identifier for this node. Must only be composed of alphanumeric characters (letters and numerals)
* shorttext: not used
* groups: an array of groups to which this node belongs. Not used
* type: One of "tile" (only one currently available)
* x: a value, in pixels, of the x position of the node within the parent container (eg: the holding [div])
* y: a value, in pixels, of the y position of the node within the parent container (eg: the holding [div])
* either:
     * sum: an array of translatorCodes that will be summed to provide the node's values or
     * calculator: an object made up of:
         * prefetchfields: an array of translatorCodes which will be used in the calculation. For example: 

        `["revenue.total"]`
         * calculatorstring: a string representation of the function that the calculator will calculate. For example:

        `"return Math.round(d['revenue.total']+(d['revenue.total'])*1000)/10;"}`

* layers: an array of layers that make up the constituent parts of the node (see below)

          "nodes": [
                    {"id":"TotalLiabilities",
                     "shorttext":"Total Liabilities",
                     "groups":["balancesheet"],
                     "type":"tile","x":186,"y":200,
                     "sum":["liabilities.total"],
                     "layers":[]},
                     ...
                   ]

## layers
The constituent parts of a node. Each layer is a [type]. Layers are drawn in the order they are presented which therefore determines the depth of the layers on the screen. 

### Type: rect
Draws a rectangle
* width: the width, in pixels, of the containing rectangle
* height: the height, in pixels, of the containing rectangle
* yadd: an offset, in pixels, to the parent y-position
* xadd: an offset, in pixels, to the parent x-position
* spec: an object containing:
   * fill: a colour value (#xxxxxx or "red") for the bar's fill
   * stroke: a colour value (#xxxxxx or "red") for the rectangle's border
   * strokewidth: a value, in pixels, for the width of the border around the rectangle
   * rx: a value, in pixels, for the horizontal rounding of all the bar's corners. rx and ry are normally equal.
   * ry: a value, in pixels, for the vertical rounding of all the bar's corners. rx and ry are normally equal.

### Type: barchart
Draws the columns for a bar chart using the parent's values
* width: the width, in pixels, of the containing rectangle
* height: the height, in pixels, of the containing rectangle
* yadd: an offset, in pixels, to the parent y-position
* xadd: an offset, in pixels, to the parent x-position
* title: an object containing:
   * shortext: needed?
   * dataformat:
* scale: One of:
   * "self"
   * "fields"
* scalefields: used if [scale] is set to "fields"
   * an array of translatorCodes that will be summed to establish the upper and lower scale bounds
* spec: an object containing:
   * fill: a colour value (#xxxxxx or "red") foe the bar's fill

