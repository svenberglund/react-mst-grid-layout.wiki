# How to use the SubscriberGrid.js (this is a draft)
1.  Implement the renderElement funciton in your own implentation of the GridElementSuper class

Example:
```

export default class GridElementColor extends GridElementSuper{
  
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
