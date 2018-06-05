## Basic Overview

### File structure

To add a new plugin, create a folder in `plugins/layout` for layout plugins or `plugins/content` for content plugins
(details for these types are documented by ORY in the [User Guide on gitbook](https://ory.gitbooks.io/editor/content/#how-it-works).)

In the folder you need a few things (they can be copied as templates from the folder `plugins/template`):

* `package.json`: with `name` as used for import, `"version": "0.0.0"` (so it is resolved correctly by `lerna`), scripts as in the other plugins and `peerDependencies` to `react` and `react-dom`
* `LICENSE`: Apache 2.0 License file
* `README.md`: with the package name for later npm export
* `src` folder with the source files for the plugin. Serlo plugin developers typically break the src files into the following parts
	* `index.js` - Exports the plugin definition for the editor.
	* `index.render.js` - a shortened index.js for rendering only (not editing)
	* `index.stories.js` - defines the stories for the storybook - add a story for every distinct test case for convenient testing. 
	* `plugin.js` - exports the name and version of the plugin for use in all index files
	*	`component` - the component - 
	* `index.css` - an optional css stylesheet (styles are often defined in component js files)

The file tree of editor plugins will be described in greater detail in the **SECTION**

### Test new plugins in the example

Import your plugin in `.storybook/helpers/Renderer.js` and add it to `const editorPlugins` and `const renderPlugins`. You can then use the plugin in any of the existing stories and add additional stories in your `src/index.stories.js` file.


***
## Writing the Plugin

### Content Plugins

Plugins have two basic parts, one plugin definition and a ReactJS component. However Serlo developers build these parts with a modular design. Furthermore, we've added a storybook feature for developers to easily test their plugins as they develop. All three of these parts will be explained in detail. We will consider the code highlighting plugin "highlight" which is included in this repository.


The file tree of the highlight plugin (before installing packages) is as follows:
```
.
├── LICENSE
├── package.json
├── README.md
└─── src
   ├── Component
   │   ├── Display
   │   │   └── index.js
   │   ├── index.js
   │   └── Input
   │       └── index.js
   ├── index.css
   ├── index.js
   ├── index.render.js
   ├── index.stories.js
   └── plugin.js
```
At the Root directory some necessary files are included, but we're only interested in the package.json (to which we will later return). The source files are stored in the src directory.
`index.css` is an optional style sheet, one can also set styles in the js files - this is standard for in the Serlo development process for plugins. We will first examine the `index.js` file, it contains the definition of the plugin.

##### The Plugin Definition
The plugin definition is used when the plugin is imported by the storybook in `ory-editor-plugins/.storybook/helpers/Renderer.js`. It exports every part of the plugin.
``` jsx
import InfoIcon from 'material-ui-icons/Code'
import React from 'react'

import Highlight from './Component'
import plugin from './plugin'

export default {
  ...plugin,
  Component: Highlight,
  IconComponent: <InfoIcon />,
  text: 'Code Highlight'
}
```
It is necessary to import the React library and an icon for the plugins menu in the ory editor. The third import statement imports the react component.
The fourth imports the name and version info from `./src/plugin.js`.  The first line in the export statement calls the following lines from that file
``` jsx
name: 'schul-cloud/content/highlight',
version: '1.0.0'
```
The name and version are defined in the `plugin.js` file for use across multiple documents in the ory code base, this avoids inconsistencies in naming and versioning that could prevent the plugin from being properly loaded. 

The second line exports the React component, which we'll examine later on, but basically the React component defines all the behaviour of your plugin.

The last two lines export the Icon and text title for the editor menu.

###### The secondary plugin definition
`index.js` only defines the plugin for the editor state. To save on memory usage, we use the definition in `index.render.js` when in render mode. This file is simply a shortened version of the `index.js` file which exports only the parts needed for the renderer. The plugin name and version and the react component:
``` jsx
import Highlight from './Component/Display'

import plugin from './plugin'

export default {
  ...plugin,
  Component: Highlight
}
```
Notice that the `index.render.js` imports Highlight from `./Component/Display` instead of `./Component/`. This will be explained later, but this is for the same basic reason that we have two plugin definitions, `./Component/Display` contains everything in the React component that  is needed for the renderer.

#### The React Component
The react component defines all of the behaviour of your plugin.
```
Component
├── Display
│   └── index.js
├── index.js
└── Input
  	└── index.js
```
Here the react component of the highlight plugin is separated into three parts, the Display component, the input component and the component definition for the edit state. 

##### The component definition
We'll first consider the the component definition which is imported in `/src/index.js`:
``` jsx
import React, { Component } from 'react'

import Display from './Display'
import Input from './Input'

class Highlight extends Component {
  handleValueChange(event) {
    const target = event.target
    const value = target.type === 'checkbox' ? target.checked : target.value
    const name = target.name

    this.props.onChange({
      [name]: value
    })
  }

  render() {
    const { readOnly, state } = this.props
    const { text, language, lineNumbers } = state

    return (
      <div>
        {readOnly ? (
          <Display {...this.props} />
        ) : (
          <Input
            handleValueChange={this.handleValueChange.bind(this)}
            text={text}
            language={language}
            lineNumbers={lineNumbers}
          />
        )}
      </div>
    )
  }
}

export default Highlight
```
The preprocessor statements import React, Component from React, `./Display/index.js`, and `./Input/index.js`. And defines some behaviour for the renderer while in edit mode. The render function tells the browser to render the content stored in the props of the objects current state and calls the `handleValueChange()` function to make a state change when a user enters input.

Next we look at the definition of the input forms seen in the edit mode:
##### Input/index.js

This part of the component handles input in edit mode. And is only imported in /src/Component/index.js because it is not needed when in render mode.
``` jsx
import React, { Component } from 'react'

class Input extends Component {
  render() {
    const style = {
      textarea: {
        height: '250px',
        width: '100%',
        padding: '5px',
        fontFamily: 'Menlo, Monaco, "Courier New", monospace'
      },
      spaceRight: {
        marginRight: '5px'
      }
    }
    const { text, language, lineNumbers, handleValueChange } = this.props

    return (
      <form>
        <div>
          <textarea
            value={text}
            name="text"
            onChange={handleValueChange}
            style={style.textarea}
          >
            {text}
          </textarea>
        </div>
        <span style={{ marginRight: '15px' }}>
          <input
            type="text"
            value={language}
            name="language"
            onChange={handleValueChange}
            placeholder="Language"
            style={style.spaceRight}
          />
          <a
            href="https://github.com/conorhastings/react-syntax-highlighter/blob/master/AVAILABLE_LANGUAGES_HLJS.MD"
            target="_blank"
          >
            Available languages
          </a>
        </span>
        <span>
          <input
            id="lineNumbers"
            type="checkbox"b
            checked={lineNumbers}
            name="lineNumbers"
            onChange={handleValueChange}
            style={style.spaceRight}
          />
          <label htmlFor="lineNumbers" style={{ fontWeight: 'normal' }}>
            Show line numbers
          </label>
        </span>
      </form>
    )
  }
}

export default Input
```
Here we define two text input fields and a checkbox. The user can enter input into these three fields. All input is handled by the `handleValueChange()` function from `/src/Component/index.js`. The input from the text area field is rendered in display mode and modified by the input of the language field and the show link numbers checkbox. Each object also styling and default inputs defined. 

##### Display/index.js
The display component defines what should be rendered in the browser in display mode:
``` jsx
import React, { Component } from 'react'
import SyntaxHighlight from 'react-syntax-highlighter'
import { light } from 'react-syntax-highlighter/styles/prism'

class Display extends Component {
  render() {
    const { state } = this.props
    const { text, language, lineNumbers } = state

    return (
      <SyntaxHighlight
        language={language || 'text'}
        showLineNumbers={lineNumbers || false}
        style={light}
      >
        {text || 'Switch into edit mode then paste your sourcecode here...'}
      </SyntaxHighlight>
    )
  }
}

export default Display
```
This document defines what is rendered in display mode and is included in `/src/Component/index.js` and `/src/index.render.js` as it is necessary when not in the editable state. First it imports the necessary libraries including `SyntaxHighlight from 'from-syntax-highlighter'`, a part of the react library which enables us to easily implement syntax highlighting in our plugin. The render function retreives the state information and uses those properties to render the code segment with highlighting.

#### Package.json
The `package.json**` specifies important details of your plugin for the node package manager, it also lists scripts and dependencies which are required for your plugin. Most of what must be included in the `/package.json` file is in the template (/ory-editor-plugins/plugins/templates/package.json). You must add the name of your plugin and the version number. For more information about package.json files, visit [package.json page ](https://docs.npmjs.com/files/package.json) on the npmjs website.
