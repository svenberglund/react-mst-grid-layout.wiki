# How to use the SubscriberGrid.js 

## (this is a draft)

## Four steps in how to use

1.  Implement the renderElement function in your own implementation of the GridElementSuper class

Example:
```
// This is the 'color' test implementation that uses styled components 

export default class GridElementColor extends GridElementSuper{

// The parameters given to the renderElement method:
// i : the element index, shall always be given as the 'key' property to the enclosing tag.
// l : the map with what ever data you publish to the particular element 

  static renderElement(i, l){
    let rgbMap = JSON.parse(l.subscriptionMap.get('rgb'));
    return <Wrapper key={i}>
      <ColoredWrapper txtColor={`rgb(${rgbMap['rgbH']},${rgbMap['rgbL']},${rgbMap['rgbH']})`} >
          Color: {`rgb(${rgbMap['rgbH']},${rgbMap['rgbL']},${rgbMap['rgbH']})`} 
    </ColoredWrapper>
    <div>
    <span className="text"> 
    Data: {l.subscriptionMap.get('series')}</span>
    </div>
  </Wrapper>;
  }
}
```

2.  Define a grid and add components to it using the render method you have implemented

3.  Wire the publish channels to the component indexes

4.  Start publishing to the grid!