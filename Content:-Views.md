Views are written in Pug, a NodeJS templating engine. You simply write files with .pug endings and Eta handles compiling and rendering. The [Pug website](https://pugjs.org/language/tags.html) explains the differences from HTML in syntax and features.

## Creating new views
* All files in the views directory must be contained in some subdirectory. Name the subdirectory "home" to access those files from the root URL without increasing the path. Example:
  * If a file called "page" is in views/home/ it will be found at `www.website.com/page`
  * If that file is in views/moduleName/ it will only be found at `www.website.com/moduleName/page`
* If you have installed eta-web-shared, extend each page or your module-specific layout page from the [shared layout](https://github.com/crossroads-education/eta-web-shared/blob/master/views/shared/layout.pug) to automatically link all CSS and JS files in the static directory
  * The Pug, CSS, and JS files must all have the same name (except for endings) to link properly
  * Using [Pug Inheritance features](https://pugjs.org/language/inheritance.html), any files extended from a shared one must have different block names (i.e. `block moduleName_body` instead of `block body`) to avoid overriding shared blocks
* A page-specific controller must exist to access or manipulate data and create page permissions

## Add view metadata
You can attach various metadata to a view with a JSON file, formatted to include any of the following features:
* CSS: Include CSS files for libraries or other external links without cluttering the view file itself
  * Format: Array of css references
  * Example: `"css": ["<css-link>", "<other-css-link>"]`
* JSON: Reference other JSON files to avoid redudancy
  * Format: Array of JSON file paths
  * Example: `"include": ["<path-to-json-file>", "<another-path>"]`
  * View metadata files are referenced by absolute path, without the `.json` ending: e.g., `"include": ["/foo/bar"]` will reference `/views/foo/bar.json`, no matter which module it's in.
  