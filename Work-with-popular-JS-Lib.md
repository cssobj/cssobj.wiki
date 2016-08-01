**cssobj** is good for using with vanilla JS or any JS libs like **MVC frameworks**

 - [jQuery](#jquery)
 - [ReactJS](#reactjs)
 - [Mithril](#mithril)
 - [Vue](#vue)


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

[fiddle demo](https://jsfiddle.net/futurist/vk9uu520/) Please open console and see **local class names** work!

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
    this.updateCSS = this.updateCSS.bind(this)
  }

  updateCSS () {
    this.state.obj['.nav'].fontSize = '34px'
    this.state.result.update()
  }

  render () {
    var result = this.state.result
    return (
      // .news is global css, .item .active is in cssobj local names
      <div className={result.mapClass('nav')} onClick={this.updateCSS}>
        <div className={result.mapClass('!news item active')}>
          Hello cssobj in ReactJS!
        </div>
      </div>
    )
  }
}

ReactDOM.render(<App local={true} />, document.getElementById('container'))

```

## Mithril

For mithril, please check this repo: [cssobj-mithril](https://github.com/cssobj/cssobj-mithril)

Without above repo, you can just use mithril natively as below:

[fiddle demo](https://jsfiddle.net/futurist/ppof3fhv/) Please open console and see **local class names** work!

```javascript
var component = {
  controller: function () {
    var self = this
    this.result = cssobj(obj, {local:true})
    this.updateCSS = () => {
      obj['.nav'].fontSize = '34px'
      self.result.update()
    }
  },
  view: function (ctrl) {
    var result = ctrl.result
    return m (
      result.mapSel('ul.nav'),
      m (
        result.mapSel('li.item'),
        {
          class: result.mapClass('!news item active'),
          onclick: ctrl.updateCSS
        },
        'cssobj is awesome!'
      )
    )
  }
}

m.mount(document.getElementById('container'), component)

```

## Vue

**cssobj** can use in Vue component for better capsulation.

[fiddle demo](https://jsfiddle.net/futurist/22y6vm02/) Please open console and see **local class names** work!

**HTML**
```html
<template id="my-template">
  <ul class="{{'nav' | mapClass}}" @click="updateCSS">
    <li class="{{'!news item active' | mapClass}}">cssobj is awesome!</li>
  </ul>
</template>

<div id="app">
  <my-component></my-component>
</div>
```

**JS**
```javascript
// register a custom filter
Vue.filter('mapClass', function (value) {
  return this.result.mapClass(value)
})

// you component here
Vue.component('my-component', {
  template: '#my-template',
  data: function () {
    return {
      result: cssobj(obj, {local: true})
    }
  },
  methods: {
    updateCSS: function () {
      obj['.nav'].fontSize = '34px'
      this.result.update()
    }
  }
})

new Vue({
  el: '#app'
})
```


