# How to use the SubscriberGrid.js 

## (this is a draft)

## Four steps in how to use

1.  Implement the renderElement function in your own override of the GridElementSuper class (using your own favorite UI framework)

Example:
```
export default class GridElementAwsome extends GridElementSuper{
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
Register the class with a name via the inherited register method

```
GridElementAwsome.register("colorRender", GridElementAwsome);

```


2.  Define a grid and add components to it using the render method(s) you have implemented

Render grid:

```
        <SubscriberGridLayout
          compactType="vertical" // default : none
          breakpoint="lg" // default : 'lg' = 12 columns
          rowHeight={30} // default : 30
          gridStyle={{ backgroundColor: 'LightSteelBlue' }}
        />
        {/*  All the params except gridStyle are react-grid-layout standard  */}
```
Add component:
```
    // i is the component index, the rest of the params are react-grid-layout standard
    let layoutMap = { i: '0', x: 0, y: 0, w: 4, h: 3};
    let subscriptionMap = {some:"initial data"};
    subscriberGrid.addSubscriberGridItem( `first`, "colorRender", layoutMap, subscriptionMap);

```


3.  Wire the publish channels to the component indexes

4.  Start publishing to the grid!