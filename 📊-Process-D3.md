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
  - [Step 4: Setting up the axes](#step-4-setting-up-the-axes)
  - [Step 5: Rendering the bars](#step-5-rendering-the-bars)
  - [Step 6: Keeping the code running without bugs](#step-6-keeping-the-code-running-without-bugs)
  - [So... How does the bar actually update?](#so-how-does-the-bar-actually-update)
- [Bugs :(](#bugs)
- [Reflection](#reflection)
- [Reflection resit](#reflection-resit)

## What is D3?

First of all, I want to shortly explain what D3 is:

> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation. (Bostock, n.d.)

With D3, you can make various datavisualisations:

![a lot of examples of what you can do with D3](img/charts.gif)

D3 allows you to bind data to the Document Object Model (DOM). You can then apply a datavisualization to the document.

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
The nice thing of this is that you are able to chain your functions. This complements a more readable line of code.

# Enter(), update(), exit()

D3 works in a pattern. Enter() phase, then the update phase and at last the exit().

When you select the data you want to use, you set up the connection between the data and visual domain.

TODO:FIX BASIC EXPLANATION FOR ENTER UPDATE AND EXIT

![Enter, update and exit pattern in a photo](img/working-d3.png)
*https://observablehq.com/@mitvis/introduction-to-d3*

different.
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

`totalPerProvince()`, `averagePerProvince()` and `highestPerProvince()` transform the data that was fetched. In this function I also directly update the bars. I don't need to make use of `.exit().remove()`, because I always have the same amount of bars. However, the axes and bars have to be updated.

## Step 2: Setting up the barchart

### Declaring some variables
The first part of the second step is to declare variables I am going to use.

```js
let svg 

const x = d3.scaleBand()
const y = d3.scaleLinear()
```

I will be using svg globally. `x` and `y` are being declared as scaleBand and scaleLinear pure out of convenience, since they will literally be the x- and y-axis of my barchart.

The reason that I made use of `let`, is because I don't need to assign a value to the variable. That will happen later. If I would use a const, it would require an initialization value. I will be using this variable later on in the code but for now it will stay empty.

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
svg
//making sure labels show by making use of margin
//give the container a width and height
.attr('width', 1000)
.attr('height', 900)
.append('g')
.attr('transform', 'translate(' + margin.left + ',' + margin.top + ')');
```
## Step 4: Setting up the axes
Now that we got a margin and a container where we can work in, we have to create the groups where the X and Y axis will exist in. This code will only have to run once.

```js
function initAxes(container) {
  //make the Y and X axis in this function. Wanted to have this function run only once but couldn't find a way how to.
  container
    .append('g')
    .attr('class', 'xAxis')
  container
    .append('g')
    .attr('class', 'yAxis')
}
```

## Step 5: Rendering the bars
The next step is to render the chart. 

I had **a lot of struggles** putting this datavisualisation in React. I won't tell in this wiki what was actually going on (and what weird stuff I tried) but it was something I never could've figured out myself. Shoutout to Suwi for helping me out! [If you're interested in how I fixed it, you can go to my React process here](https://github.com/sahitj001/frontend-applications/wiki/Process-React)

My barchart is interactive: You can hover over the bars to see the exact capacity and you can also change from views. The datavis has to know how you do that so I made it that I can read the values of my dropdown bar.

```js
  useEffect(() => {
    debugger;
    if(data.length) {
      // put the data I got from checkState() in draw. Then use it as argument in drawBars
      const draw = checkState();
      drawBars(svg, draw, x, y)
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
```

It all starts with `checkState()`: Based on the value of the dropdown, we render a different view. In this code I made use of a dynamic variable within `checkState()`, that is `drawFunction`. This made it really simple for me to switch between chart views. What basically happens is that every time the value in the dropdown changes, `drawFunction` is loaded with a different function that transforms the data into a correct view. 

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

When a function has been loaded into `drawFunction`, we then want to initialise the scales of the chart by doing the following: `initScales(drawFunction());`. This creates the X and Y axis with the transformed data. We then return `drawFunction` so that we can use that data where we will draw the actual bars.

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

## Step 6: Keeping the code running without bugs

```js
  useEffect(() => {
    if(data.length) {
      // put the data I got from checkState() in draw. Then use it as argument in drawBars
      const draw = checkState();
      drawBars(svg, draw, x, y)
    }
  }, [data, selectedChoice])
```

With `useEffect` I can choose which functions have to run again after the dropdown has changed. This is important, because some variables shouldn't be rerendered. For example, you don't want to keep re-creating a container after every dropdown change. with `data` and `selectedChoice` as dependency, `useEffect` will only re run the code if one of those two variables change. For example, `useEffect` will run once at the start of the code since the data has been loaded in. When the user changes the dropdown value, `selectedChoice` will have another value and `useEffect` will run once again.

## So... How does the bar actually update?

To check how the barchart updates, I learned something handy from Suwi: `debugger`. The way my code is complex so I had to wrap my head around the code to understand what it sometimes was doing.

```js
function drawBars(container, data, x, y) {
  // time to debug!
  debugger;
  const theBars = container
    .selectAll('.bar')
    .data(data)
    console.log('ENTERING', theBars)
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
    console.log('ENTER DONE')
}
```

![Debug time](img/enter-first-time.png)

When you take a closer look, you see that when the **data loads for the first time** there will be data put in `enter()`. This is important to know, because now we know that enter creates the bars. We don't want to recreate any more bars. The goal is to only update them.

By changing the value of the dropdown we go through `drawBars()` once again. In this case we want to update the bars. Via de `data` parameter of `drawBars()`, we can update the bars.

Then this interesting piece happens:

![update the bars!](img/update-bars.png)

We can now visually see that the `enter()` array is empty, which means it won't create any more bars. Instead, it will update the bars which was really nice to see!

It was quite a headache to figure out what *exactly* was going on, but after some debugging and tips from Suwi I got it figured out.

# Bugs :(

  ![Me trying to fix bugs](https://c.tenor.com/hu4sl_5rDXcAAAAC/cat-catcry.gif)

  *me trying to fix the bugs*
  
  ---

It took me weeks to finally come with the barchart I have now and I am still stuck with the same problem: My barchart is updating, but isn't removing the bars correctly. It removes the bars but then puts the updated ones in a new `<g>`. 

Another bug I found was the xAxis and yAxis kept being created. They always were empty xAxis and yAxis. The only axes that were populated, were the ones that rendered for the first time. 

My third bug was a problem with my eventhandlers. 

```js
// hover over element to see data about the bar
function handleMouseOver(e, barValue) {
  console.log("mouse over", e, barValue)
  d3.select(this)

    .transition()
    .duration(200)
    .attr("fill", "orange")

    d3.select("#capacity").html(barValue.value)
    d3.select("#province").html(barValue.key)
}
```

Somehow, my website wouldn't build if I used `d3.select` in my eventhandler if I wanted to hover over a bar. But if my mouse would leave the bar, it would be fine rendering the data of the bar. It was very strange but I think it had to do with some rendering issues as well.

All the bugs above were related to some rendering issues. I talked with Suwi about my barchart and it looked fine, we only had to make some adjustments to have the barchart work correctly on React.

In my React process I will explain more in detail of what exactly happened.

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