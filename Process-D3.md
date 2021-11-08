# Process D3

In this page I will explain how I used D3 for my datavisualisation. The reason that I don't have a separate D3 explanation page is that I want to explain D3 on the go while I am showing you my process. 

### Table of contents
1. [Process D3](#Process-D3)
2. [Using enter()](#Using-enter)
2. [Updating the dataviz](#updating-my-dataviz)
2. [Using exit()](#using-Exit)
2. [Problems](#One-big-and-small-problem-I-could-not-solve)
2. [Reflection](#Reflection)

## What is D3?

First of all, I want to shortly explain what D3 is:

> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation. (Bostock, n.d.)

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


D3 works in a pattern. Enter() phase, then the update phase and at last the exit().

When you select the data you want to use, you set up the connection between the data and visual domain.

![Enter, update and exit pattern in a photo](img/working-d3.png)
*https://observablehq.com/@mitvis/introduction-to-d3*

## Using enter()

What enter() does, is return the new data you have selected. It creates the initial join of data to elements. One example here from [d3.js](https://d3js.org/): 

```js
d3.select("body")
  .selectAll("p")
  .data([4, 8, 15, 16, 23, 42])
  .enter().append("p")
    .text(function(d) { return "I’m number " + d + "!"; });
```

You first select the elements you want to send the data to by making use of `.selectAll`. With `.data` you load the data you want to use. Next up is the `.enter()` function. If you have not enough `p` elements, with `enter()` you create enough elements until every piece of data is paired with a HTML element.

Since my dataviz is a bar chart that consists out of 3 different states, I wanted to enter() my bars for all three versions.

```jsx
function drawBars(container, data) {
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

drawBars is a function that has two parameters: container and data. In this case the container is the selected tag in the HTML so that D3 knows where to draw the bars. 

## Updating my dataviz

After you have entered your data, the next step is to choose which elements you want to update. By making use of the `update()` function, you select existing elements 

In my code I want to update the bars and axes. In the second parameter of drawBars you give the data and the data D3 has to update to. For example if the dropdown menu value is 'total' you get:

```jsx
    if (selectedChoice === 'total') {
      initScales(totalPerProvince())
      drawBars(container, totalPerProvince())
    }
```

totalPerProvince looks like:

```jsx
function totalPerProvince() {
    //calculate the total capacity per province
    const total = d3collection.nest().key(function (d) {
        return d.province
      })
      .rollup(function (d) {
        return d3.sum(d, function (y) {
          return y.capacity
        })
      }).entries(data)
      .sort((a, b) => d3.descending(a.value, b.value))

    const theBars = svg.selectAll('.bar')
      .data(total)
    //updating the bars
    theBars
      .attr('x', d => x(d.key))
      .attr('y', d => y(d.value))
      .attr('width', x.bandwidth())
      .attr('height', d => sizes.height - y(d.value))

    //by updating the domain, you set up the scaling of your axes  
    x.domain(total.map(province => province.key))
    y.domain([0, d3.max(total.map(capacity => capacity.value))])  

    //update the axes
    svg.select('.xAxis')
      .call(d3.axisBottom(x))
      .attr('transform', 'translate(0,' + sizes.height + ')')
    svg.select('.yAxis')
      .call(d3.axisLeft(y).ticks(10))

    theBars.exit()
      .remove()

    return total
  }
```

The other two provinces look almost the same, only the calculation of the data is different.

## Using Exit()

With exit() you want to remove any unnessecary elements followed by using .remove(). I had some problems with exit() and will explain that below.

### One big and small problem I could not solve

It took me weeks to finally come with the barchart I have now and I am still stuck with the same problem: My barchart is updating, but isn't removing anything. Aside from not deleting tags after updating, the dataviz works fine. I kind of got the exit() working but eventually I had problems with positioning the bars and axes. Since there was no margin for the dataviz, the Y-axis didn't display its ticks while it had them. I could get the axes eventually right, but I couldn't find a way to fix thi

The smaller bug I found was the xAxis and yAxis kept being created. I think this problem is because of how React works. Whenever something changes on the page, the whole code runs again. I didn't know a way to run my code for setting up the axes once. After a lot of Googling I thought that I found that I could try to run useEffect once:

```jsx
function MyComponent(props){
    useEffect(()=>{
        // do stuff here...
    }, []) // <-- empty dependency array
    return <div></div>
}
```

By adding an empty array as dependency, useEffect will only run once when the component has mounted. When I put my console logs in my useEffect, I could see them on the console, but whenever I tried to call functions, I didn't see them activating.

# Reflection

It was really hard for me to learn D3, the problem also was that I was behind with functional programming. I didn't have real data ready to use with D3. I could've played with fake data but in the end I needed the RDW dataset and focused more on getting the real data. I still have trouble trying to code something in D3 but now I have a general idea how it works. If I had more time I am sure I could have nailed the datavisualisation.

### Reference list

Bostock, M. (n.d.). D3.js - Data-Driven Documents. D3.Js. Retrieved 27 January 2021, from [https://d3js.org/](https://d3js.org/)

Smith, A. (2019, June 21). d3js - enter(), update() and exit(). [Bl.Ocks.Org](http://bl.ocks.org/). [http://bl.ocks.org/alansmithy/e984477a741bc56db5a5](http://bl.ocks.org/alansmithy/e984477a741bc56db5a5)

React calling a method on load only once. (2019, September 25). Stack Overflow. [https://stackoverflow.com/questions/58101018/react-calling-a-method-on-load-only-once](https://stackoverflow.com/questions/58101018/react-calling-a-method-on-load-only-once)

Satyanarayan, A. (2020, 2 maart). Introduction to D3. Observable HQ. Geraadpleegd op 8 november 2021, van https://observablehq.com/@mitvis/introduction-to-d3

Juviler, J. (2021, 2 november). SVG Files: What They Are and How to Make One. Hubspot. Geraadpleegd op 8 november 2021, van https://blog.hubspot.com/website/what-is-an-svg-file