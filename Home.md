# web.cytoscape.org

## Requirements
**Requirements for the first version of app**

### Features

#### User Input
* Accept the following data sources
  * NDEx (Network ID) - Public network only
  * Static URL (contains CX??)

#### UI Components
* Network Visualizer
* Style Selector
    * Generated from CX
* Layout
* ***Share*** Button
  * Generate URL for sharing the result
  * The URL encodes the following:
    * Network location
    * Style location
    * Zoom level

### Others
* This app uses external service for CX &rarr; Cytoscape.js JSON conversion
* Expandable
  * Should be expandable with future components
    * Table Browser
    * VizMap Editor
    * Filter
    * Manual Layout