# How to use the react-mst-grid-layout.js 

## Import npm module

```
npm install react-mst-grid-layout --save-dev
```

## Four steps in how to use

### (1) Define your own grid element class in which you implement a renderElement function
For now we are doing the class and function definition below without inheritance. The plan is to update this documentation (and the module) with a slightly more elegant way of doing this the es6 way as a Override of the GridElementSuper class. The below way of doing it will still be supported however.

Implement it using your own favorite UI framework (for examples using echarts-for-react and styled-components see [demo branch](https://github.com/svenberglund/react-mst-grid-layout/tree/demo/src/grid-elements)).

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
content of the map. You can also fall back on the super class implementation that does just the same.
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
Add component:
```
    grid = RMGL.mstGrids.getGrid("defaultGrid");

    // i is the component index, the rest of the params are react-grid-layout standard
    let layoutMap = { i: '0', x: 0, y: 0, w: 4, h: 3};
    let subscriptionMap = {some:"initial data" , some_other: "initial data" };
    grid.addMstGridItem( "awsome", layoutMap, subscriptionMap);

```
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
