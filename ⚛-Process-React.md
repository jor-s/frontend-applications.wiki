# Process React

### Table of contents

# Why did I choose React?

I read so many articles about React but I had no idea what it exactly was and heard so many people talking about it. I quickly got very interested in this framework and wanted to build something for myself in React. I quickly realized that this was a lot of work and had no idea where to start. 

## React vs Vue

- Background

React was firstly created to support the needs of Facebook. They currently maintain React. The fact that React is being used by big companies shows that this framework has a long future ahead. There most likely will be long-term support for it.

Vue was built by one developer. From the beginning that the developer started working on Vue, the project was completely open-source. 

- Syntax

In Vue you make use of HTML templates to write your code. You can easily separate the CSS, JS and HTML in the same file.

React makes use of JavaScript Expressions (JSX) that combine HTML and CSS together into Javascript.

- Team project

I have used Vue in my team project and I noticed that you can put all the styles, javascript and the HTML in one file and you can still easily maintain the code. In React, when you import a css file into your component and there is a selector being modified, this selector will then be modified for the whole webpage and not only for the component. In Vue, only the selectors in that component would be modified.

# Process React

Since I wasn't able to get my bundle working properly on pure javascript, I instantly switched over to coding my dataviz in React. I will go step by step how I achieved this.

## A couple of other things I learned during the course 

As a complete beginner with component based frameworks, the first thing I had to get used to, was naming my files starting with a capital letter. React doesn't accept files that don't start with a capital letter when you want to use them as a component. An example could be `<Barchart/>`. The reason for this is that if a component name isn't named with a capital letter, it will be treated like a built-in element such as a `<div>`.

I also realized that if I import a .css file into a component and something in that file selects a selector, this style will be applied for all components linked to this one. For example, let's say:

```css
p{
color:green;
}
```

Now all my p's will be green even the ones the components that didn't have the .css files imported to.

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

I then started to write some code to fetch my data.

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



### Learning about useStates

I learned how to use states. When I set up a state in the headcomponent, I can give this as a prop to the other components linked to this one. I wanted to experiment with states so I set my dropdown-box and data in a state.

This is how I did for my dropdown box:

```jsx
const choices = [ {value:'total', name: 'Total capacity'}, {value:'average', name: 'Average capacity'}, {value:'max', name:'Highest capacity parking garage'}]
const [choice, setChoice] = useState("total") //set state to total

<select id="filterChoice" onChange={(e) => setChoice(e.target.value)}>
          {choices.map((choice) => (
            <option key={choice.value} value={choice.value}>{choice.name}</option>
          ))}
        </select>
```

I first made an array with objects. Each object had a value and name. I then would pass these objects on to my dropdown box. React has a neat event handler called onChange. By making use of onChange on our dropdown box, we can set the state each time the value changes.

After having spent way too much time on cleaning my data, I uploaded the json to github gists. I then fetched the data and set the state to the data I fetched. Since useEffect always runs after something has changed on the page, I had to create an if statement that checks if the data state wasn't empty. If it wasn't empty, it would fetch the data from github. Else it wouldn't do nothing.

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
  // when component has been mounted, useEffect will run once. Although, every time there is a change on the page, useEffect will run once more and then also keep fetching data.
  // the if statement is here so that useEffect won't keep re-fetching the data from github
  if (data.length === 0) {
    getData()
  }
})
```

### Pushing the states as props for a component

I wanted to keep my data and dropdown box data global. If I ever needed this data in another component, I could access it from the headcomponent. The next step was to send the states as props to my dataviz component.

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

A very nice thing was that I now could check the state of the dropdown box.

```jsx
function checkState() {
    //when the state of the dropdown changes, the bar will render something different
    initAxes(container)
    if (selectedChoice === 'total') {
      initScales(totalPerProvince())
      drawBars(container, totalPerProvince())
    }
    if (selectedChoice === 'average') {
      initScales(averagePerProvince())
      drawBars(container, averagePerProvince())
    }
    if (selectedChoice === 'max') {
      initScales(highestPerProvince())
      drawBars(container, highestPerProvince())
    }
  }
```

And of course was it very nice that I could use the data whenever I wanted to. 

```jsx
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
```

# Reflection

When I am looking back at the previous weeks, I think I spent most time on cleaning my data. At second place comes making the dataviz and at last working in React. In the early weeks I spent too much time on trying to clean the data and coming up with a new concept. I shouldn't have tried to come up with too complex of a concept and just gone with something achievable within two weeks. I am sometimes too stubborn and want to find something out myself. I should've asked help earlier and didn't really do that. In the end I am mostly proud at the data cleaning since I saw myself improve greatly. If I take a look at my dataviz, I wanted to solve all the problems it had but I just didn't have enough time and had to start working on React. I got my concept working on React but I wanted to go a deeper and learn more of the framework. All in all I am satisfied with the work I have done but next time I just should ask earlier for some help. 

### Hooks

I also learned of Hooks. I used the useEffect Hook. By using useEffect, you tell React that your code has to do something after rendering. In the above text there was a way to only execute useEffect once but I couldn't get it working. 

### Reference list

Isaiah, A. (2018, July 31). How to troubleshoot React errors. Pusher Blog. [https://blog.pusher.com/troubleshoot-react-errors/](https://blog.pusher.com/troubleshoot-react-errors/)

King, J. (2019, October 11). React onChange Events (With Examples). Upmostly. [https://upmostly.com/tutorials/react-onchange-events-with-examples#add-onchange-handler-input](https://upmostly.com/tutorials/react-onchange-events-with-examples#add-onchange-handler-input)

Nowak, M. (2020, July 6). Vue vs React in 2021: Which Framework to Choose and When. Monterail. [https://www.monterail.com/blog/vue-vs-react-2020](https://www.monterail.com/blog/vue-vs-react-2020)