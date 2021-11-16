# 📊Process D3
### Table of contents

- [📊Process D3](#process-d3)
  - [What is D3?](#what-is-d3)
  - [SVG vs pixel-based pictures](#svg-vs-pixel-based-pictures)
  - [Selecting elements in the HTML with D3](#selecting-elements-in-the-html-with-d3)
- [Enter(), update(), exit()](#enter-update-exit)
- [Making my barchart](#making-my-barchart)
  - [Step 1: Fetching my data from my Github gist.](#step-1-fetching-my-data-from-my-github-gist)
  - [Step 2: Setting up the barchart](#step-2-setting-up-the-barchart)
  - [Step 3: Creating margins for my barchart](#step-3-creating-margins-for-my-barchart)
  - [Step 4: Initialising the axes](#step-4-initialising-the-axes)
  - [Step 5: Rendering the bars](#step-5-rendering-the-bars)
- [One big and small problem I could not solve](#one-big-and-small-problem-i-could-not-solve)
  - [Fixing the problems](#fixing-the-problems)
- [Reflection](#reflection)
- [Reflection resit](#reflection-resit)

## What is D3?

First of all, I want to shortly explain what D3 is:

> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation. (Bostock, n.d.)

With D3, you can make various datavisualisations:

![a lot of examples of what you can do with D3](img/charts.gif)

D3 allows you to bind data to the Document Object Model (DOM). You can then apply a datavisualization to the document.

One very very noticeable thing about D3 is that it makes use of the web's current standards: HTML, SVG and CSS. You don't have to relearn a new way to code. If browsers would introduce new features, you could implement them immediately into your dataviz.

Another strong feature of D3 is that you can debug in-browser with the element-inspector. You have instant feedback on how you manipulate your DOM.

## SVG vs pixel-based pictures

With D3, you can visualize data in any way you want. You feed it data and it is your choice how you want to make your dataviz. The biggest upside of using D3 is that it renders elements in the form of SVG. 

SVG stands for Scalable Vector Graphics. If you use an SVG, you get images that can scale up to any resolution. A SVG contains data that makes sure that you can resize it however you want. SVG's files are written in XML, that's a markup language to store data about the SVG. The code tells the SVG what shapes, colours and text it contains.

If you want to make charts and graphs, the best way is to make use of SVG's. D3 makes it possible to render charts and graphs in the form of SVG's. Another cool thing is that you can style SVG's while you can't restyle pixel-based pictures. Resizing isn't possible as well. The more you zoom in on pixel-based pictures, the more pixelated it becomes while SVG's stay hairsharp.

![SVG vs pixel-based image](img/svg-vs-png.png)

One downside of using SVG's is that they use CPU power to calculate the scaling of their image. If you make use of a lot of SVG's it might slow down your PC when you are resizing them.

## Selecting elements in the HTML with D3

Usually you would style and select elements like this in your Javascript:

```js 
var paragraphs = document.getElementsByTagName("p");
for (var i = 0; i < paragraphs.length; i++) {
  var paragraph = paragraphs.item(i);
  paragraph.style.setProperty("color", "blue", null);
}
```

With D3 you can do this in a quicker and more readable way. 

```js
d3.selectAll("p").style("color", "blue");
```
The nice thing of this is that you are able to chain your functions. This complements a more readable line of code. If you've already noticed, you are also able to style the elements via the code. You can style both with code and CSS although I think it is better to style with CSS.

## Enter(), update(), exit()

### enter()

D3 works in a pattern. Enter() phase, then the update phase and at last the exit(). Here is a viual representation of how D3 works.

![Enter, update and exit pattern in a photo](img/working-d3.png)
*https://observablehq.com/@mitvis/introduction-to-d3*

In the `enter()` phase, you create new nodes for incoming data.

```js
// example from d3js.org
d3.select("body")
  .selectAll("p")
  .data([4, 8, 15, 16, 23, 42])
  .enter().append("p")
    .text(function(d) { return "I’m number " + d + "!"; });
```

If you currently make use of fewer nodes than that there is data, D3 will go into the `enter()` selection. 
### update()

When you want to update your data, you first have to select all the elements you want to update. You then use `.data()` to feed the data to the elements. Like I earlier said, is that if you have fewer nodes than needed, D3 will go into `enter()` and append as many elements as needed.

```js
// example from d3js.org
// Update…
var p = d3.select("body")
  .selectAll("p")
  .data([4, 8, 15, 16, 23, 42])
    .text(function(d) { return d; });

// Enter…
p.enter().append("p")
    .text(function(d) { return d; });
```

### exit()

After you have updated your dataviz, the next step is to remove any unneeded nodes. You do this by going into the `exit()` phase followed by chaining `.remove()`.

```js
// example from d3js.org
// Exit…
p.exit().remove();
```
# Making my barchart

## Step 1: Fetching my data from my Github gist.

Before I am able to show my bars I first have to fetch my data from the internet. Since I use React as my Javascript framework I made use of useStates. This way I can store my data and use it everywhere. If there is no data in `data`, `getData()` will run.

```js
const url = 'https://gist.githubusercontent.com/sahitj001/26850a99179af9f089a879f00cc7daad/raw/d276697fc13e60c07f2bec4078da9148f74dcf79/parkingData.json'

const [data, setData] = useState([])
useEffect(() => {
  // fetching the data from github
  const getData = async () => {
    try {
      const data = await d3.json(url)
      setData(data)
    } catch (error) {
      console.log(error)
    }
  }
  // when component has been mounted, useEffect will run once. Although, every time there is a change on the page, useEffect will run once more and then also keep fetching data.
  // the if statement is here so that useEffect won't keep re-fetching the data from github
  if (data.length === 0) {
    getData()
  }
})
```

## Step 2: Setting up the barchart

### Declaring some variables
The first part of the second step is to declare variables I am going to use.

```js
let svg 
let container

const x = d3.scaleBand()
const y = d3.scaleLinear()
```

I will be using svg and container globally. `x` and `y` are being declared as scaleBand and scaleLinear pure out of convenience, since they will literally be the x- and y-axis of my barchart.

The reason that I made use of `let`, is because I don't need to assign a value to the variable. That will happen later. If I would use a const, it will require an initialization value. I will be using this variable later on in the code but for now it will stay empty.

### scaleBand() and scaleLinear()
> Band scales are convenient for charts with an ordinal or categorical dimension. -ObservableHQ

Since a bar chart contains categories, a scale band is nessecary for my datavisualisation. The band scale is used for the horizontal axis.

> d3.scaleLinear constructs creates a scale with a linear relationship between input and output.

What scaleLinear does, is it creates the 'length' of the bars. Scalelinear will be used for my vertical axis.

Both scaleBand and scaleLinear make use of a domain and range. Since my dataset is about capacity per province, the X axis will contain the name of the provinces as domain and the Y axis has the number of parking garages.

Range is used to define which data will be rendered. I want to render all my data, so I make sure that every piece of my data is selected in my range.

See this example from [ObservableHQ](https://observablehq.com/@d3/d3-scaleband):

![scaleband example](img/scaleband.png)

```js
//I'm using rangeRound, because I want whole parking garages, not 0.5 garage.
    x.rangeRound([0, sizes.width])
    y.rangeRound([sizes.height, 0])
```

The coordinates in the Y axis are flipped, because we render the datavis in a SVG. This means that the coordinates are flipped and that the you set the max value at the start of your range. The data will flip automatically when rendering the datavis.

### Selecting my HTML tag with D3
In my HTML I created a SVG element with an id named `svg`. The way D3 works is that you select or create a HTML element and within that element you make your barchart. 

```js
//selecting the SVG tag in the HTML
svg = d3.select('#svg')
//give the container a width and height
.attr('width', 1000)
.attr('height', 900);
```

I immediately give it a width and height so that I can create some space for my barchart.

## Step 3: Creating margins for my barchart
I quickly found out that if my chart doesn't have any margins for my axes, they won't show up since there isn't any space for the labels. I can create space by using margins on my canvas. I do this first to create a `<g>` tag with D3. Then I can give that group an attribute.

![margin convention](img/margins.png)
*https://observablehq.com/@mitvis/introduction-to-d3*


To to show my axes correctly, I followed [the margin convention of ObservableHQ](https://observablehq.com/@d3/margin-convention). I declared an object globally and had my keys as the positions. Now I can use this object whenever I needed.

```js
const margin = {
  top: 50,
  left: 50,
}
```

```js
container = svg
//making sure labels show by making use of margin
.append('g')
.attr('transform', 'translate(' + margin.left + ',' + margin.top + ')');
```
## Step 4: Initialising the axes
Now that there is a group tag, it was time to create the axes:

```js
function initAxes(container) {
  //make the Y and X axis in this function. Run this function only once
  container
    .append('g')
    .attr('class', 'xAxis')
  container
    .append('g')
    .attr('class', 'yAxis')
}
```
## Step 5: Rendering the bars
So the axes are being created and the data has been fetched. The next step is to load the data into the chart. 

I had **a lot of struggles** putting this datavisualisation in React. I won't tell in this wiki what was actually going on (and what weird stuff I tried) but it was something I never could've figured out myself. Shoutout to Suwi for helping me out! [If you're interested in how I fixed it, you can go to my React process here](https://github.com/sahitj001/frontend-applications/wiki/Process-React)

My barchart is interactive: You can hover over the bars to see the exact capacity and you can also change from views. The datavis has to know how you do that so I made it that I can read the values of my dropdown bar.

```js
  useEffect(() => {
    debugger;
    if(data.length) {
      // put the data I got from checkState() in draw. Then use it as argument in drawBars
      const draw = checkState();
      drawBars(container, draw, x, y)
    }
  }, [data, selectedChoice])

    function initScales(data) {
    // set domain equal to number of provinces and also make sure there is padding inbetween bars
    x.domain(data.map(province => province.key))
    x.padding(0.2)
    // set domain equal to the parking capacity 
    y.domain([0, d3.max(data.map(capacity => capacity.value))])

    x.rangeRound([0, sizes.width])
    y.rangeRound([sizes.height, 0])
  }

 function checkState() {
    //when the state of the dropdown changes, the bar will render something different
    let drawFunction;
    if (selectedChoice === 'total') {
      drawFunction = totalPerProvince;
    }
    if (selectedChoice === 'average') {
      drawFunction = averagePerProvince;
    }
    if (selectedChoice === 'max') {
      drawFunction = highestPerProvince;
    }
    initScales(drawFunction());
    return drawFunction;
  }

  function drawBars(container, data, x, y) {
  const theBars = container
    .selectAll('.bar')
    .data(data)

  theBars.enter()
    .append('rect')
    .attr("fill", "white")
    .attr('class', 'bar')
    .attr('x', d => x(d.key))
    .attr('y', d => y(d.value))
    .attr('width', x.bandwidth())
    .attr('height', d => sizes.height - y(d.value))
    .on('mouseover', handleMouseOver)
    .on('mouseout', handleMouseOut)
}
```

It all starts with `checkState()`: Based on the value of the dropdown, we render a different view. In this code I made use of a dynamic variable within `checkState()`, it is `drawFunction`. This made it really simple for me to switch between chart views. What basically happens is that every time the value in the dropdown changes, `drawFunction` is loaded with a different function. 

```js
function totalPerProvince() {
    //calculate the total capacity per province
    const total = d3collection.nest().key(function (d) { //with .key you create for each unique element a key, so we should get 12 provinces
        return d.province
      })
      .rollup(function (d) { //with .rollup you take all the individual values in each key
        return d3.sum(d, function (y) { //and then sum them up
          return y.capacity
        })
      }).entries(data) //the data we are using
      .sort((a, b) => d3.descending(a.value, b.value)) //then sort data from high to low

    const theBars = svg.selectAll('.bar')
      .data(total)

    //updating the bars
    theBars
      .attr('x', d => x(d.key))
      .attr('y', d => y(d.value))
      .attr('width', x.bandwidth())
      .attr('height', d => sizes.height - y(d.value))

    //update domains
    x.domain(total.map(province => province.key))
    y.domain([0, d3.max(total.map(capacity => capacity.value))])

    //update the axes
    svg.select('.xAxis')
      .call(d3.axisBottom(x))
      .attr('transform', 'translate(0,' + sizes.height + ')')
    svg.select('.yAxis')
      .call(d3.axisLeft(y)
        .ticks(10))

```


`totalPerProvince()`, `averagePerProvince()` and `highestPerProvince()` transform the data that was fetched in the beginning. In this function I also directly update the bars. I don't need to make use of `.exit().remove()` because I always have the same amount of bars. However, the axes and bars have to be updated.

```js
 function checkState() {
    //when the state of the dropdown changes, the bar will render something different
    let drawFunction;
    if (selectedChoice === 'total') {
      drawFunction = totalPerProvince;
    }
    if (selectedChoice === 'average') {
      drawFunction = averagePerProvince;
    }
    if (selectedChoice === 'max') {
      drawFunction = highestPerProvince;
    }
    initScales(drawFunction());
    return drawFunction;
  }

      function initScales(data) {
    // set domain equal to number of provinces and also make sure there is padding inbetween bars
    x.domain(data.map(province => province.key))
    x.padding(0.2)
    // set domain equal to the parking capacity 
    y.domain([0, d3.max(data.map(capacity => capacity.value))])

    x.rangeRound([0, sizes.width])
    y.rangeRound([sizes.height, 0])
  }
```

We then initialise the X and Y axes with the returned value from `drawFunction`. After the initialization of these axes, `checkState()` will return the data of drawFunction.

```js
  function drawBars(container, data, x, y) {
  const theBars = container
    .selectAll('.bar')
    .data(data)

  theBars.enter()
    .append('rect')
    .attr("fill", "white")
    .attr('class', 'bar')
    .attr('x', d => x(d.key))
    .attr('y', d => y(d.value))
    .attr('width', x.bandwidth())
    .attr('height', d => sizes.height - y(d.value))
    .on('mouseover', handleMouseOver)
    .on('mouseout', handleMouseOut)
}
```

At last we draw the bars of the visualization with `drawBars()`. It first enters all the data and with the information from `drawFunction`, it will update the bars, the axes and ticks.

# One big and small problem I could not solve

It took me weeks to finally come with the barchart I have now and I am still stuck with the same problem: My barchart is updating, but isn't removing anything, but not in the correct way. React works in a way that if something changes on the page, everything re-renders. I had to fix this but had no way how to.

The smaller bug I found was the xAxis and yAxis kept being created. I think this problem is because of how React works. Whenever something changes on the page, the whole code runs again. I didn't know a way to run my code for setting up the axes once. 

## Fixing the problems

During my resit I fixed these problems. I will explain them in my React process, since they are React related.

Another bug because of a rendering issue was that I couldn't use one of my event handlers. My mouseover event would give errors because my parking data wasn't rendered yet. Now that everything renders correctly, I can make use of the mouseover eventhandler without having any errors.

# Reflection
It was really hard for me to learn D3, the problem also was that I was behind with functional programming. I didn't have real data ready to use with D3. I could've played with fake data but in the end I needed the RDW dataset and focused more on getting the real data. I still have trouble trying to code something in D3 but now I have a general idea how it works. If I had more time I am sure I could have nailed the datavisualisation.

# Reflection resit
After having more time and help from the lecturers, I progressed way more than last year. I finally have a working dataviz and React app. I am really happy with the way how everything works together. I had no idea how to tackle the rerendering issue with React but fortunately one of the lecturers knew how to solve this problem. [More about React in my React process](https://github.com/sahitj001/frontend-applications/wiki/Process-React)

### Reference list

Bostock, M. (n.d.). D3.js - Data-Driven Documents. D3.Js. Retrieved 27 January 2021, from [https://d3js.org/](https://d3js.org/)

Smith, A. (2019, June 21). d3js - enter(), update() and exit(). [Bl.Ocks.Org](http://bl.ocks.org/). [http://bl.ocks.org/alansmithy/e984477a741bc56db5a5](http://bl.ocks.org/alansmithy/e984477a741bc56db5a5)

React calling a method on load only once. (2019, September 25). Stack Overflow. [https://stackoverflow.com/questions/58101018/react-calling-a-method-on-load-only-once](https://stackoverflow.com/questions/58101018/react-calling-a-method-on-load-only-once)

Satyanarayan, A. (2020, 2 maart). Introduction to D3. Observable HQ. Geraadpleegd op 8 november 2021, van https://observablehq.com/@mitvis/introduction-to-d3

Juviler, J. (2021, 2 november). SVG Files: What They Are and How to Make One. Hubspot. Geraadpleegd op 8 november 2021, van https://blog.hubspot.com/website/what-is-an-svg-file