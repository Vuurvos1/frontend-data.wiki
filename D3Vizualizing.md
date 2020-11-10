# Visualizing using d3.js

D3.js or D3 (short for Data-Driven Documents) is a JavaScript library for producing dynamic and interactive data vizualizations. D3 helps you to vizualize your data using SVG's HTML and CSS.

## D3 update loop

When creating a new data vizualization we want to create and bind data to our document and display them on screen.

Lets say we want to create a circle for each datapoint in our dataset.

first we select all existing circles in the svg that will be our data vizualiztion, this can be done using the `sellectAll()` operator.

```js
const svg = select('#container').append('svg');

svg.append('g').selectAll('circle');
```

Now we have a selection in which we want to plot our data. We can now fill it with elements to represent our data.

```js
const data = [2, 8, 7, 1];

svg.data(data).enter().append('circle');
```

The data method binds the data from the data variable to elements, Each element in the data array gets bound to a new DOM element.

The data method procuces three virtual selections:

- update - existing of elements that have had their data updated
- enter - placeholders for any new elements
- exit - the remaining elements that don't have their data attributes updated

### .enter

```js
svg.selectAll('circle').data(data).enter().append('circle');
```

This code will create a cirlce inside the svg for each item in the given dataset

### .exit

```js
const svg = select('#container').append('svg');

svg.append('g').selectAll('circle').data(data).exit();
```

The Exit selection is the selection of existing DOM elements in the current selection for which no new data element was found.

So if there were five DOM elements in the selection and we only provided 4 data points, the exit selection would contain the fifth DOM element.

`.exit()` is often followed by `.remove()` since we want to get rid of the elements that have no data, the remove operator deltetes these elements from the DOM.

## .attr

using `.attr` you can add atributes to the elements you are adding to your vizualization.

```js
svg
  .append('g')
  .selectAll('circle')
  .data(points)
  .enter()
  .append('circle')
  .attr('class', 'garageCircle')
  .attr('cx', (d) => {
    const lat = Number(d.location.latitude);
    const long = Number(d.location.longitude);
    return projection([long, lat])[0];
  })
  .attr('cy', (d) => {
    const lat = Number(d.location.latitude);
    const long = Number(d.location.longitude);
    return projection([long, lat])[1];
  })
  .attr('r', (d) => radiusScale(radiusValue(d)));
```

with attr you can detirmine where to place elements and what size they should be, is this code example each circle will get a class named `garageCirle`, gets positioned using _cx_ and _cy_ based on location data from the _points_ dataset and last an `r` this is the radius of the circle and is based on the garage capasity, a variable in the dataset.

With `.attr('class', 'className')` I add classes to the element and style this class using CSS. You could also style the elements inline using `.style('fill', 'hotpink')`

## maps
