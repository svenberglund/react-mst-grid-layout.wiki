# How to use the SubscriberGrid.js 

## (this is a draft)
When this framework is [a little more feature complete and has been tested more](https://github.com/svenberglund/SubscriberGrid/projects/1) it will be packed in a node module (everything that is now in the 'framework' folder in the source to this project). For now, you have to do a lot of different messy imports for this to work but this will be taken care of... eventually.

## Four steps in how to use

1.  **Implement the renderElement function** in your own override of the GridElementSuper class (using your own favorite UI framework)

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
GridElementAwsome.register("aswsome", GridElementAwsome);

```


2.  **Define a grid and add components** to it using the render method(s) you have implemented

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
    let subscriptionMap = {some:"initial data" , some_other: "initial data" };
    subscriberGrid.addSubscriberGridItem( "awsome", layoutMap, subscriptionMap);

```
3.  **Wire the publish channels** to the component indexes

```
    // save the subscriptions in a map if you want to be able to unsubscribe
    this.state.subscriptions.set(componentIndex, subscribeToChannel(componentIndex, channelIndex ));
```


4. **Start publishing** to the grid!

```
    publish(channelIndex, {some : "awsome data", some_other : "amusing data" });
```
