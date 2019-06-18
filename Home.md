# How to use the react-mst-grid-layout.js 

## Import npm module

```
npm install react-mst-grid-layout --save-dev
```

## Four steps in how to use

1.  **Implement the renderElement function** in your own grid element class.\ 
(For now we are doing this in pure es5. Soon to come up: This documentation will be updated with a es6 version of doing this as a Override of the GridElementSuper class ) 

Implement it using your own favorite UI framework

Example:
```
import RMGL from 'react-mst-grid-layout'; // RMGL object exposes entire API


export default class GridElementAwsome{
        static renderElement(i, sm) {

                // In this method you do whatever you want with sm, which is the 'subscription map' i.e.
                // the data that you have published to the grid item. Only you know what that data is...
                // ...well OK if you don't know then you can use a implementation like below that lists the
                // content of the map (or fall back on the super class which does just the same).

                // The only rule here is that you shall use the i parameter as key for the enclosing div.

                let listItems =[...sm.keys()].map((key) =>
                        <li key={key}>{key} : {sm.get(key)}</li>
                );
                return <div key={i}>
                        <ul>{listItems}</ul>
                </div>;
        };
}
```
Register the class with a name via the register method:

```
RMGL.GridElementSuper..register("awsome", GridElementAwsome)

```


2.  **Define a grid and add components** to it using the render method(s) you have implemented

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
3.  **Wire the publish channels** to the component indexes

```

    // save the subscriptions in a map if you want to be able to unsubscribe (the component
    this.state.subscriptions.set(componentIndex, RMGL.PubSubAPI.subscribe(componentIndex, channelIndex ));
```


4. **Start publishing** to the grid!

```
    publish(channelIndex, {some : "awsome data", some_other : "amusing data" });
```
