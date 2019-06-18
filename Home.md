# How to use the react-mst-grid-layout.js 

## Import npm module

```
npm install react-mst-grid-layout --save-dev
```

## Four steps in how to use

### (1) Define your own grid element class in which you implement a renderElement function

Implement it using your own favorite UI framework (examples using _echarts-for-react_ and _styled-components_ are available in [demo branch](https://github.com/svenberglund/react-mst-grid-layout/tree/demo/src/grid-elements)).

Example:
```
import RMGL from 'react-mst-grid-layout'; // RMGL object exposes entire API


export default class GridElementAwsome{
        static renderElement(i, sm) {
                // The only rule here is that you shall use the i parameter as key for the enclosing div.
                // with sm (the subscription data map) you do what ever you want, see below

                let listItems =[...sm.keys()].map((key) =>
                        <li key={key}>{key} : {sm.get(key)}</li>
                );
                return <div key={i}>
                        <ul>{listItems}</ul>
                </div>;
        };
}
```
**remark**\
In the renderElement method you do whatever you want with sm, which is the 'subscription data map' i.e.
the data that you intend to publish to the grid item. Only you know what that data is...
...well OK if you don't know then you can use a implementation like the above that lists the
content of the map. You can also start by falling back on the super class implementation that does just the same.
```
static renderElement(i, sm) {
        return RMGL.GridElementSuper.renderElement(i, sm);
    }
```

Now register the class with a name via the register method:

```
RMGL.GridElementSuper.register("awsome", GridElementAwsome)

```


### (2) Define a grid and add components to it using the render method(s) you have implemented

Render grid:

```
        <RMGL.MstGridLayout
          compactType="vertical" // default : none
          breakpoint="lg" // default : 'lg' = 12 columns
          rowHeight={30} // default : 30
          gridStyle={{ backgroundColor: 'LightSteelBlue' }}
        />
        {/*  All the params except gridStyle are react-grid-layout standard  */}
```
**remark**\
To tweak and design your grid the way you want it, there are plenty of configuration options exemplified 
at [react-grid-layout project](https://strml.github.io/react-grid-layout/examples/0-showcase.html).

Add component:
```
    grid = RMGL.mstGrids.getGrid("defaultGrid");

    // i is the component index, the rest of the params are react-grid-layout standard
    let layoutMap = { i: '0', x: 0, y: 0, w: 4, h: 3};
    let subscriptionMap = {some:"initial data" , some_other: "initial data" };
    grid.addMstGridItem( "awsome", layoutMap, subscriptionMap);

```
**remark**\
In this case the _i_ param in the _layoutMap_ object is the index that needs to be unique and that later (below) shall be reused to wire the component to a publish channel. The rest of the params in _layoutMap_ are again react-grid-layout standard and are documented and described on the [project show case pages](https://strml.github.io/react-grid-layout/examples/0-showcase.html).

### (3) Wire the publish channels to the component indexes

```

    // save the subscriptions in a map if you want to be able to unsubscribe 
    // (i is the component index)  

    this.state.subscriptions.set(i, RMGL.PubSubAPI.subscribe(i, channelIndex ));
```


### (4) Start publishing to the grid!

```
    publish(channelIndex, {some : "awsome data", some_other : "amusing data" });
```
