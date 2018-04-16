## Basic Overview

### File structure

To add a new plugin you create a folder in `plugins/layout` for LayoutPlugins or `plugins/content` for ContentPlugins
(details for these types are documented by ORY in the [User Guide on gitbook](https://ory.gitbooks.io/editor/content/#how-it-works).)

In the folder you need a few things (they can be copied as templates from the folder `plugins/template`:

* `package.json`: with `name` as used for import, `"version": "0.0.0"` (so it is resolved correctly by `lerna`), scripts as in the other plugins and `peerDependencies` to `react` and `react-dom`
* `README.md`: with the package name for later npm export
* `src` folder with the source files for the plugin.

### Test new plugins in the example

Firstly, import your plugin in `.storybook/helpers/Renderer.js` and add it to `const plugins`. You can then use the plugin in any of the existing stories and add additional stories in your `src/index.stories.js` file.

***
## Writing the Plugin

### Content Plugin

Plugins have two basic parts, one plugin definition and a ReactJS component. A minimal plugin definition looks as follows:
```
import React, {Component} from 'react'

// You are obviously not limited to material-ui, but we really enjoy
// the material-ui svg icons!
import StarIcon from 'material-ui/svg-icons/toggle/star'

// This is the ReactJS component which you can find below this snippet
import InputTextField from './Component'

export default {
  Component: InputTextField,
  IconComponent: <StarIcon />,
  name: 'example/content/input-text-field',
  version: '0.0.1',
  text: 'Input Text Field'
}
```