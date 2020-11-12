# Visualizing using d3.js

D3.js or D3 (short for Data-Driven Documents) is a JavaScript library for producing dynamic and interactive data visualizations. D3 helps you to visualize your data using SVG's HTML and CSS.

## D3 update loop

When creating a new data visualization, we want to create and bind data to our document and display them on screen.

Let's say we want to create a circle for each data point in our dataset.

First, we select all existing circles in the SVG that will be our data visualization. This can be done using the `sellectAll()` operator.

```js
const svg = select('#container').append('svg');

svg.append('g').selectAll('circle');
```

Now we have a selection in which we want to plot our data. We can now fill it with elements to represent our data.

```js
const data = [2, 8, 7, 1];

svg.data(data).enter().append('circle');
```

The data method binds the data from the data variable to elements. Each element in the data array gets bound to a new DOM element.

The data method produces three virtual selections:

- update - existing of elements that have had their data updated
- enter - placeholders for any new elements
- exit - the remaining elements that don't have their data attributes updated

### .enter

```js
svg.selectAll('circle').data(data).enter().append('circle');
```

This code will create a circle inside the SVG for each item in the given dataset

### .exit

```js
const svg = select('#container').append('svg');

svg.append('g').selectAll('circle').data(data).exit();
```

The Exit selection is the selection of existing DOM elements in the current selection for which no new data element where found.

So if there were five DOM elements in the selection and we only provided 4 data points, the exit selection would contain the fifth DOM element.

`.exit()` is often followed by `.remove()` since we want to get rid of the elements that have no data, the remove operator deletes these elements from the DOM.

## .attr

Using `.attr` you can add attributes to the elements you are adding to your visualization.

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

With attr you can determine where to place elements, how big they should be and how to style them. In this code example, each circle will get a class named `garageCirle`, gets positioned using _cx_ and _cy_ based on location data from the _points_ dataset and last an `r` this is the radius of the circle and is based on the garage capacity, a variable in the dataset.

With `.attr('class', 'className')` I add classes to the element and style this class using CSS. You could also style the elements inline using `.style('fill', 'hotpink')`

## The update loop in my visualization

First I initialize a barchart in the document

```js
// initialize barchart
const barMargin = {
  left: 200,
  right: 20,
  top: 20,
  bottom: 40,
};

const barSvg = chartSetup('#bar svg', barMargin);

// setup barchart scales
const xScale = scaleLinear().range([0, barSvg.w]);

const yScale = scaleBand().range([0, barSvg.h]).padding(0.1);

const g = barSvg
  .append('g')
  .attr('transform', `translate(${barMargin.left}, ${barMargin.top})`);

// setup axises
const barY = g.append('g').call(axisLeft(yScale));
const barX = g
  .append('g')
  .call(axisBottom(xScale))
  .attr('transform', `translate(0, ${barSvg.h})`);
```

After initializing the bar chart I can run the `drawBarChart(data)` function with the new data I want to plot in the graph

```js
  /**
 * Update an existing barchart with new data
 * @param {object} data - object array containg data from the hexagon
 */
  function drawBarChart(data) {
    // setup axis values
    const xValue = (d) => {
      return Number(d.capacity);
    };

    const yValue = (d) => {
      return d.areadesc;
    };

    const xScale = scaleLinear()
        .domain([0, max(data, xValue)])
        .range([0, barSvg.w]);

    const yScale = scaleBand()
        .domain(data.map(yValue))
        .range([0, barSvg.h])
        .padding(.1);

    // draw the axis
    barY.call(axisLeft(yScale));
    barX.call(axisBottom(xScale));

    const u = g.selectAll('rect').data(data);

    u
        .enter()
        .append('rect') // Add a new rect for each new elements
        .merge(u) // get the already existing elements as well
        .transition() // and apply changes to all of the
        .attr('y', (d) => {
          return yScale(yValue(d));
        } )
        .attr('width', (d) => {
          return xScale(xValue(d));
        })
        .attr('height', yScale.bandwidth());

    u.exit().remove();
  }
}
```

First I set up the new scales so they can represent the new data.

Now to update the bar chart I use enter and append to create new elements if needed. I use merge to select already existing `rect` elements which I can update

After all, elements are created I use `exit().remove()` to delete any `rect` elements that I do not need.
