
## cssobj only localize class names

```Javascript
result = cssobj({
  'div#nav.active[title="abc"]': { width: '10px' }
}, {local: true})

```

Rendered css:

```css
div#nav.active_i3e8bsj1_[title="abc"]': { width: 10px; }
```

Here only the class name `.active` will be localized, that's the nature of CSS (ID is unique, tag name is designated)

So if you use cssobj, use **class** to localize your name, into seperate **space**

## How space defined

The default localization way is to add a random string **after** the class name, this random string called **space**

In above example, `space == "_i3e8bsj1_"`, you can get it using `result.space`

The algorithm of the random string roughly is: `String from Math.random` (the `i3e8bsj`) <kbd>+</kbd> `global counter` (the `1`)

Each call of cssobj, the global counter increased, so there's almost no chance to have 2 identical space in a page

You can **define** your own **random** method using `local: { random: your_func }` option, example: `random: ()=>+new Date`

You can **define** your **space** using `local: { space: '_your_space_' }` option, it's recommanded to add `_` at both end

That way you can manually get a space, more predicable

Assume 2 designer on their own part of work, they can define their own space:

- **Designer 1**: `cssobj(style, {local: {space: '_james_'}})`

- **Designer 2**: `cssobj(style, {local: {space: '_merry_'}})`

They can freely style their page using class, no conflict

## Control More Details

You can control which class map to which name, using `local: { localNames: { nav: 'classA', item: 'classB' } }`

When cssobj process class names, it first check the `localNames` object, if match a key, will use that value as localized result

So object `{ '.nav': {}, '.active': {}, '.item': {} }` will be localized as:

```css
.classA {}
.active_i3e8bsj_ {}
.classB {}
```

Your team can share a common table to define some class as global map, others will become local map






