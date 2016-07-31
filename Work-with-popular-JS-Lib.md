**cssobj** is good for using with vanilla JS or any JS libs like **MVC frameworks**

Think below code at head of your page:

```javascript
var obj = {
  '.nav': {
    '.item': {
      color: 'blue',
      '&.active': {
        color: 'red'
      }
    }
  }
}

```

Just like your normally use with plain css, just beware of **local class names**

You may want to use with:

## jQuery

```javascript
// get result from cssobj
var result = cssobj(obj)
var localResult = cssobj(obj, {local: true})

// no local class names
$('.nav .item').append(...)
$(dom).addClass('news active')


// with local class names
$(localResult.mapSel('.nav .item')).append(...)
$(dom).addClass(localResult.mapClass('!news active'))
```

## ReactJS

You can just set cssobj into state in your component.

```javascript
import React from 'react'
import ReactDOM from 'react-dom'

class App extends React.Component {
  constructor (props) {
    super(props)

    this.state = {
      obj: obj,
      result: cssobj(obj, {local: props.local })
    }
  }

  render () {
    return (
        // .news is global css, .item .active is in cssobj local names
        <div className={this.state.result.mapClass('!news item active')} >
          Hello cssobj in ReactJS!
        </div>
    )
  }
}

ReactDOM.render(<App local={true} />, document.getElementById('container'))

```

## Mithril

For mithril, please check this repo: [cssobj-mithril](https://github.com/cssobj/cssobj-mithril)

Without above repo, you can just use mithril natively as below:

```javascript
var component = {
  controller: function () {
    this.result = cssobj(obj)
  },
  view: function (ctrl) {
    return m(ctrl.result.mapSel('li.nav'),
             {
               class: ctrl.result.mapClass('!news item active')
             },
             'cssobj is awesome!'
            )
  }
}

m.mount(document.getElementById('container'), component)

```
