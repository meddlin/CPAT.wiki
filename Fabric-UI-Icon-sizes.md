Normally you would change the `font-size` CSS property, but it's not quite that simple with Fabric UI.

From: https://github.com/OfficeDev/office-ui-fabric-react/issues/4885

There is a special `style: {}` prop passed to an `IconButton` that allows the "size" of the icon to change. Ironic enough, it's a `fontSize` property that's being used. Another (custom) `style` prop is included to show the difference between a "normal" style prop and the `iconProps` style prop.

```js
<IconButton style={{'color': 'white' }}
    iconProps={{ iconName: 'globalNavButton', style: { fontSize: 20 } }} 
    ... />
```