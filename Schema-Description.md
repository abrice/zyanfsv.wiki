## Node types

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
   * A list of translatorCodes that will be summed to establish the upper and lower scale bounds
* spec: an object containing:
   * fill: a colour value (#xxxxxx or "red") foe the bar's fill

