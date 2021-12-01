# Process React

### Table of contents

- [Process React](#process-react)
- [Why did I choose React?](#why-did-i-choose-react)
- [One big problem putting D3 in React](#one-big-problem-putting-d3-in-react)
  - [Trying to render less](#trying-to-render-less)
  - [Trying to put functions in useStates](#trying-to-put-functions-in-usestates)
  - [Tried putting my data fetch in the same component where I am running my dataviz](#tried-putting-my-data-fetch-in-the-same-component-where-i-am-running-my-dataviz)
  - [Maybe a general update pattern would help?](#maybe-a-general-update-pattern-would-help)
  - [Checking if an element exists](#checking-if-an-element-exists)
  - [Trying to run useEffect only once](#trying-to-run-useeffect-only-once)
  - [Finding out what *actually* was going on](#finding-out-what-actually-was-going-on)
- [Rendering the data with React](#rendering-the-data-with-react)
  - [A couple of other things I learned during the course](#a-couple-of-other-things-i-learned-during-the-course)
  - [Step 1: Fetching the data](#step-1-fetching-the-data)
  - [Step 2: Pushing the data to my components](#step-2-pushing-the-data-to-my-components)
  - [Step 3: Setting up some variables](#step-3-setting-up-some-variables)
  - [Step 4: useStates for my event handlers and data](#step-4-usestates-for-my-event-handlers-and-data)
  - [Step 5: Setting up the X and Y axis](#step-5-setting-up-the-x-and-y-axis)
  - [Step 6: Checking the state of my barchart](#step-6-checking-the-state-of-my-barchart)
  - [Step 7: Rendering the axes](#step-7-rendering-the-axes)
  - [Step 8: Rendering the bars](#step-8-rendering-the-bars)
  - [Step 9: Event handlers on the bars](#step-9-event-handlers-on-the-bars)
- [Reflection](#reflection)

# Why did I choose React?

I read so many articles about React but I had no idea what it exactly was and heard so many people talking about it. I quickly got very interested in this framework and wanted to build something for myself in React. I quickly realized that this was a lot of work and had no idea where to start. 

# One big problem putting D3 in React

For frontend-data I put D3 in React, because I couldn't get my bundler working. During this period I encountered some problems, but the biggest one was: **Re-rendering issues**. In my [D3 process](https://github.com/sahitj001/frontend-applications/wiki/%F0%9F%93%8A-Process-D3) I tell how I built my dataviz, but I didn't tell about the re-rendering issues because I found that that belongs to the React process.

The problem lays within this code:

```js
  svg = d3.select('#svg')
//give the container a width and height and create a group element where we will render our chart in.
.attr('width', 1000)
.attr('height', 900)
.append('g')
//making sure labels show up by making use of margin
.attr('transform', 'translate(' + margin.left + ',' + margin.top + ')');

  svg
    .append('g')
    .attr('class', 'xAxis')
  svg
    .append('g')
    .attr('class', 'yAxis')
```
After having made my first version of my barchart, I found out that every time I update the dataviz, it creates new axes and a container in the HTML. I had no idea what to do so I was trying to figure out how I can run this piece of code *only once*.

## Trying to render less 

The first idea that came in mind was to try render less. I found out through `console.log` that my code was re-rendered **three times**. After Googling a lot, I found [this article on Stackoverflow.](https://stackoverflow.com/questions/61254372/my-react-component-is-rendering-twice-because-of-strict-mode). I then started looking for Strict Mode in my React App which I then removed from my project. Now my project re-renders only twice when it starts up. I knew that my code had to render twice, because I was pulling data from an API. When my project is starting up, it first has no data in its chosen array. When the data has been loaded in, React will re-render all the code because a state changes.

In the end, the barchart still kept creating a new container and axes. So I kept looking for a solution.

## Trying to put functions in useStates

I figured that if I wanted to run code only once, I could create a useState and put a function in it. By reading [this article I found on Medium](https://medium.com/swlh/how-to-store-a-function-with-the-usestate-hook-in-react-8a88dd4eede1) I tried putting functions in an useState. It would look like this:

```js
const [myFunction, setFunction] = useState( () => initAxes() )

myFunction()

function runOnce(){
  setFunction('empty')
}

runOnce()
```

Unfortunately, I couldn't get the code working. I also thought that this would be a weird hack if I got this working so I tried looking for another way to solve this problem.

## Tried putting my data fetch in the same component where I am running my dataviz

I was still stuck with the rendering issue and thought that maybe I could move my data fetching into my component so that it wouldn't keep recreacting axes and a container. But this didn't have any effect at all so I reverted all the code.

## Maybe a general update pattern would help?

Figuring out how to solve this problem turned out way harder than I expected. Another way I tried to solve this problem was to make a general update pattern. Basically every time I transform my data, each function that transforms the data also has its own update pattern. I removed all the update patterns from all data transforming functions and then made a general enter-update-exit pattern:

```js
          function selectionChangedX(data){
            x.domain(data.map(item => item.key))
            // Update the domain so the new y maximum is taken into account
            y.domain([0, d3.max( data.map(capacity => capacity.value) )] );
            const bars = group.selectAll('.bar')
                .data(data)
              console.log(bars)
            //The update selection
            bars
                .attr('x', d => x(d.key))
              .attr('y', d => y(d.value))
              .attr('width', x.bandwidth())
              .attr('height', d => sizes.height - y(d.value))
            //The enter selection
            bars
                .enter()
                .append('rect')
                .attr('class', 'bar')
                    .attr('x' ,d => x(d.key))
                .attr('y', d => y(d.value))
                .attr('width', x.bandwidth())
                .attr('height', d => sizes.height - y(d.value))
            //The exit selection
            bars
              .exit()
              .remove()
            //Update the ticks on the axes
            svg.select('.axis-x')
                .call(d3.axisBottom(x)).attr('transform', 'translate(0,' + sizes.height + ')')
            svg.select('.axis-y')
                .call(d3.axisLeft(y).ticks(10))
          }
```
In hindsight, this wouldn't have solved the initial problem. The code was still creating a new container and axes. On to the next attempt.

## Checking if an element exists

The next attempt kind of made some progress but ultimately didn't work out.

```js
  //https://stackoverflow.com/questions/5629684/how-can-i-check-if-an-element-exists-in-the-visible-dom
  var element =  document.getElementsByClassName('xAxis');
  if (typeof(element) != 'undefined' && element != null && element.length>0)
  {
      console.log('CHECKING ELEMENT', element)
  } else{
      //render stuff
      initAxes()
      console.log('it aint here, so im rendering')
  }
```
This was working solution for my axes, *but not for my container*. The reason for this is that I needed my container variable outside of a function since I needed it global and this code had to be fired immediately or else nothing would render. The reason for this is that D3 renders everything within the container I made. And thus I had to look for another way to tackle the issue.

## Trying to run useEffect only once

I learned through [this article](https://javascript.plainenglish.io/how-to-call-a-function-with-react-useeffect-only-once-when-the-component-mounts-7f6ed5191553) that you could make `useEffect` render only once by doing:

```js
useEffect(() =>{
//do stuff
}, [])
```
By making the dependency array empty, the code will only run once on render. I really thought that this was **the solution** to my rendering issues. But after using this code, the code that had to be executed didn't run.. or so I thought.

## Finding out what *actually* was going on

After having sought out help from one of my lecturers, Suwi, I finally realized what actually was going on. 

The way React works is that it executes the code **first** and then sets up the DOM **secondly**. In D3 you have to select elements to create your barchart so if those elements are not there, the chart won't render. *this was exactly the issue I was getting*.

The solution to the render issue was: Waiting for the DOM to be set up *and then execute my code*.

```js
document.addEventListener('DOMContentLoaded', (event) => {
  svg = d3.select('#svg')
//give the container a width and height and create a group element where we will render our chart in.
.attr('width', 1000)
.attr('height', 900)
.append('g')
//making sure labels show up by making use of margin
.attr('transform', 'translate(' + margin.left + ',' + margin.top + ')');
// create X and Y axis group after the DOM has completely rendered. This code will be just like the code above, only run once.
initAxes(svg);
})

```

I didn't have to make use of `useEffect` to render my code only once, because the DOM will be only set up once. By solving this problem, my barchart was free of bugs and now works correctly as it should.

# Rendering the data with React

Since I wasn't able to get my bundle working properly on pure javascript, I instantly switched over to coding my dataviz in React. In this section I will show how I render my datavisualisation with React. Before going into the details I want to give a big shoutout to [Curran Kelleher's 11 hour longdatavisualisation tutorial](https://www.youtube.com/watch?v=2LhoCfjm8R4).

## A couple of other things I learned during the course 

As a complete beginner with component based frameworks, the first thing I had to get used to, was naming my files starting with a capital letter. React doesn't accept files that don't start with a capital letter when you want to use them as a component. An example could be `<Barchart/>`. The reason for this is that if a component name isn't named with a capital letter, it will be treated like a built-in element such as a `<div>`.

I also realized that if I import a .css file into a component and something in that file selects a selector, this style will be applied for all components linked to this one. For example, let's say:

```css
p{
color:green;
}
```

Now all my p's will be green, even the ones the components that didn't have the .css files imported to.

I noticed that in Vue, I didn't have this problem. The CSS written was limited to the component it was in. 

## Step 1: Fetching the data
For this assignment it is essential to fetch the data from an external source. I put the data I got from functional programming in a [github gist](https://gist.github.com/sahitj001/26850a99179af9f089a879f00cc7daad). 

```json
{
  // a json object
  "name":"P+R Station Appingedam (Appingedam)",
  "id":"fc749565-1fe9-42f0-920a-3b4e718d62f9",
  "province":"Groningen",
  "capacity":22
}
```

I then started to write some code to fetch my data:

```js
  const getData = async () => {
    try {
      const data = await d3.json(url)
      setData(data)
    } catch (error) {
      console.log(error)
    }
  }
  getData()
```
## Step 2: Pushing the data to my components

### Learning about Hooks
Through the lectures I learned about Hooks. You got a variety of hooks. There are two types of components in React: Functional and Class components. Class components are Javascript classes that extend from `React.Component`. These have state and lifecycle methods.

```
// example from https://blog.logrocket.com/a-guide-to-usestate-in-react-ecb9952e406c/

class Message extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      message: ‘’    
    };
  }

  componentDidMount() {
    /* ... */
  }

  render() {
    return <div>{this.state.message}</div>;
  }
}
```

I won't be making use of Class components, but of Functional components. I felt more comfortable coding in Functional components.

> Functional components are functions that just accept arguments as the properties of the component and return valid JSX -Esteban Herrera

```js
// example from https://blog.logrocket.com/a-guide-to-usestate-in-react-ecb9952e406c/

function Message(props) {
  return <div>{props.message}</div>
}
// Or as an arrow function
const Message = (props) =>  <div>{props.message}</div>
```

There are no state or lifecycle methods in Functional components, but you can make use of Hooks.

> React Hooks are functions that add state variables to functional components and instrument the lifecycle methods of classes. They tend to start with `use`. -Esteban Herrera

I will be using two Hooks for my project:
- useState
- useEffect

With useStates I add states to my function component. If I would use states in a class, it would be an object. A state in a function component can be anything.I wanted to experiment with useStates so I set my dropdown-box and data in a state.

This is how I did for my dropdown box:

```js
const choices = [ {value:'total', name: 'Total capacity'}, {value:'average', name: 'Average capacity'}, {value:'max', name:'Highest capacity parking garage'}]
const [choice, setChoice] = useState("total") //set state to total

<select id="filterChoice" onChange={(e) => setChoice(e.target.value)}>
          {choices.map((choice) => (
            <option key={choice.value} value={choice.value}>{choice.name}</option>
          ))}
        </select>
```

I first made an array with objects. Each object had a value and name. I then would pass these objects on to my dropdown box. React has a neat event handler called onChange. By making use of onChange on our dropdown box, we can set the state each time the value changes.

After having spent *way too much time* on cleaning my data, I uploaded the json to github gists. I then fetched the data and set the state to the data I fetched. 

```jsx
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
}, [])
```


Now that I set up my dropdown and fetched my data, the next step is to send all the information to the component that is going to use it:

```jsx
<BarChart data={data} selectedChoice={choice} />
```

I named my variables data and selectedChoice, then I gave them both the states. Now I could use the state data in BarChart.js. By giving my component function a parameter named 'props', I could retrieve the state data I sent to my component.

```jsx
const {
    data,
    selectedChoice
  } = props;
```

By using the code above, I can now make use of the data that was given to me.

## Step 3: Setting up some variables

```js
  // margins for axes
  const margin = {
    top: 50,
    left: 50,
    bottom:50,
    right:50
  }
  
  const sizes = {
    width:1000,
    height: 600,
  }

  const innerHeight = sizes.height - margin.top - margin.bottom;
  const innerWidth = sizes.width - margin.left - margin.right;  
```

These variables are needed to set up the size of my dataviz. I also define the margins for my axes, or else they don't have any space in my dataviz.


## Step 4: useStates for my event handlers and data

Since I wanted to get more familiar with useStates, I figured that I could make more use of these Hooks:

```js
    const [hoverCap, setHoverCap] = useState('Hover over a bar!')
    const [hoverProv, setHoverProv] = useState('Hover over a bar!')
    const [selectedData, setSelectedData] = useState([])
```

`selectedData` will have an important role later on. I want to make use of this `useState` to know what data React has to render.

## Step 5: Setting up the X and Y axis

Just like in rendering the chart with D3, you have to set up the domain and range for the chart.

```js
    const x = d3.scaleBand()
    .domain(selectedData.map(province => province.key))
    .range([0, innerWidth])
    .padding(0.2)
  
    const y = d3.scaleLinear()
    .domain([0, d3.max(selectedData.map(capacity => capacity.value))])
    .range([innerHeight, 0])
```

## Step 6: Checking the state of my barchart

In my previous dataviz I coded a way to check the state of my dropdown box. I found that I could re-use this code for my React chart. There have been some adjustments made though. I only set my state to `drawFunction`. I don't need to initialize the axes like in my D3 chart since React will do the rendering.

```js
// run checkstate if data is loaded or if dropdown bar is changed.
useEffect(() => {
    if(data.length) {
    checkState()
  }
}, [data, selectedChoice])

function checkState() {
//when the state of the dropdown changes, the bar will render something different
//drawFunction is a dynamic variable which means it contains a different function depending on the state of the dropdown 
//totalPerProvince, averagePerProvince and highestPerProvince transform the fetched data and returns this.
let drawFunction;
if (selectedChoice === 'total') {
drawFunction = totalPerProvince
}
if (selectedChoice === 'average') {
drawFunction = averagePerProvince
}
if (selectedChoice === 'max') {
drawFunction = highestPerProvince
}
  setSelectedData(drawFunction)
}
```

I also removed the update pattern from the transforming functions, because React will do all the rendering. The only thing I have to do, is put the data into React.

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
  
      return total
    }
```

## Step 7: Rendering the axes

It was quite a tedious process to get the axes showing up. The positioning of my axes was quite confusing at times and so I had to hardcode them a bit.

```js
        {/* start with making the x axis */}
        <g transform={`translate(0, ${sizes.height})`}>
        <line x1={900} transform={`translate(0, ${-100})`} stroke="royalblue" />

        {/* I map the labels and then render them in the HTML */}
        {x.domain().map( d =>
            <text
            style={{ textAnchor: 'middle' }}
            fontSize={10}
            fill={'white'}

            // set positioning of each label, might look a bit crooked but hey couldn't find another way ¯\_(ツ)_/¯
            x={x(d) + 30}
            y="-80px"
            >

            {/* show the data in the HTML */}
            {d}
            </text>
        )}
        </g>
```

```js
        {/* render the y axis stroke */}
        <g>
        <line y2={506} stroke="royalblue" />

        {/* create upper tick of y axis  */}
        <line   
            x2={-6}
            stroke='royalblue'
        />

        {/* mapping the labels */}
        {y.ticks(10).map(tickValue => (
            <g>
                {/* create ticks of y axis */}
                <line x2={-6}
                    stroke='royalblue'
                    y={y(tickValue) + 5}
                    transform={`translate(0, ${y(tickValue)})`}
                ></line>
                {/* create text labels */}
                <text
                    key={tickValue}
                    style={{ textAnchor: 'end' }}
                    fill={'white'}
                    fontSize={10}
                    //setting the position of the ticks
                    y={y(tickValue) + 5}
                    x={-8}
                >
            {/* show the data in HTML */}
            {tickValue}
          </text>
          </g>
        ))}
        </g>     
```

 One small problem I had, was that my Y axis didn't show any ticks, but only the labels (so basically only the text). I have no idea why it didn't show the ticks but I think because D3 doesn't handle the rendering. So I created the ticks myself.

 ## Step 8: Rendering the bars

Rendering the bars with React felt somewhat simpler than when doing it in D3. Primarily because there is no enter-update-exit phase. You just feed the data to React and it will render accordingly.

```js
         {/* render the bars */}
          {selectedData.map(d => <rect 
          x={x(d.key)} 
          y={y(d.value)} 
          width={x.bandwidth()} 
          height={500 - y(d.value)} 
          fill={"white"}
          value={d.value}
          province={d.key} 
          onMouseOver={overBar}
          onMouseLeave={leaveBar}
           />)} 
```

So what happens is that the data that's in `selectedData` will be mapped. Each rectangle will receive a position with `x` and `y`. It then receives a width and height. I then also give the rectangle two extra variables for my event handlers: `value` and `province`.

## Step 9: Event handlers on the bars
React has built-in event handlers. The ones I used were `onMouseOver` and `onMouseLeave`.

```js
    function overBar(e){
        console.log("checking for value: ", e.target)
        const currentHoverValue = e.target.getAttribute('value')
        const currentHoverKey = e.target.getAttribute('province')
        e.target.setAttribute("fill", 'orange')
        setHoverCap(currentHoverValue)
        setHoverProv(currentHoverKey)
      }

      function leaveBar(e){
          e.target.setAttribute('fill', 'white')
      }

      //HTML
      <p className = "bar-p" > Province: <span> {hoverCap}</span></p >
      <p className = "bar-p" > Capacity: <span> {hoverProv} </span></p >
```

When you hover over a rectangle, I grab the data from the `value` and `province` variable that is stored in the element. I then put this in my useStates and render this in the HTML.

# Reflection

When I am looking back at the previous weeks, I think I spent most time on cleaning my data. At second place comes making the dataviz and at last working in React. In the early weeks I spent too much time on trying to clean the data and coming up with a new concept. I shouldn't have tried to come up with too complex of a concept and just gone with something achievable within two weeks. I am sometimes too stubborn and want to find something out myself. I should've asked help earlier and didn't really do that. In the end I am mostly proud at the data cleaning since I saw myself improve greatly. If I take a look at my dataviz, I wanted to solve all the problems it had but I just didn't have enough time and had to start working on React. I got my concept working on React but I wanted to go a deeper and learn more of the framework. All in all I am satisfied with the work I have done but next time I just should ask earlier for some help. 

### Reference list

Isaiah, A. (2018, July 31). How to troubleshoot React errors. Pusher Blog. [https://blog.pusher.com/troubleshoot-react-errors/](https://blog.pusher.com/troubleshoot-react-errors/)

King, J. (2019, October 11). React onChange Events (With Examples). Upmostly. [https://upmostly.com/tutorials/react-onchange-events-with-examples#add-onchange-handler-input](https://upmostly.com/tutorials/react-onchange-events-with-examples#add-onchange-handler-input)

Nowak, M. (2020, July 6). Vue vs React in 2021: Which Framework to Choose and When. Monterail. [https://www.monterail.com/blog/vue-vs-react-2020](https://www.monterail.com/blog/vue-vs-react-2020)

Herrera, E. (2021, 8 januari). useState in React: A complete guide. LogRocket Blog. Retrieved 29 november 2021, from https://blog.logrocket.com/a-guide-to-usestate-in-react-ecb9952e406c/#whatdoesthereactusestatehookdo

Au-Yeung, J. (2021, June 22). How to Call a Function with React useEffect Only Once When the Component Mounts? Medium. Retrieved November 29, 2021, from https://javascript.plainenglish.io/how-to-call-a-function-with-react-useeffect-only-once-when-the-component-mounts-7f6ed5191553

Stackoverflow. (2011, April 12). How can I check if an element exists in the visible DOM? Retrieved November 29, 2021, from https://stackoverflow.com/questions/5629684/how-can-i-check-if-an-element-exists-in-the-visible-dom

Petri, H. (2020, April 29). How to store a function with the useState hook in React. Medium. Retrieved November 29, 2021, from https://medium.com/swlh/how-to-store-a-function-with-the-usestate-hook-in-react-8a88dd4eede1

Copes, F. (2018, October 17). How to wait for the DOM ready event in plain JavaScript. Flavio Copes. Retrieved December 1, 2021, from https://flaviocopes.com/dom-ready/

[Observable HQ](https://observablehq.com/) is an honorable mention. if I needed to know something about D3, I would be able to find it there.