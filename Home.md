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
                // content of the map (or fall back on the super class which does just the same)..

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

2.  Define a grid and add components to it using the render method you have implemented

3.  Wire the publish channels to the component indexes

4.  Start publishing to the grid!