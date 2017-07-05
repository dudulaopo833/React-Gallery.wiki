# Question:
let url = '../images/' + item.fileName;
//let imageUrl = require(url); //Cannot get the image

let imageUrl = require('../images/' + item.fileName); //Can get the image

# Key need in below case:
imageData.forEach(function(value,index){
  imageFigure.push(<ImgFigureComponent data={value} key={index}/>);
});//如果没有key 属性，会有这个Warning: Each child in an array or iterator should have a unique "key" prop. Check the render method of `AppComponent`