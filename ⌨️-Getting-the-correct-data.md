# ⌨️ Getting the correct data

Throughout the weeks, the Tech students and lecturers found where to find all unique ID's of the garages. This meant that you eventually could pull all the garages from the API.

You can find all the unique ID's via [npropendata.rdw.nl/v2](https://npropendata.rdw.nl/parkingdata/v2). When you open this page, you will find a huge array with objects. Each object contained about the following:

```js
  name: "P+R Station Appingedam (Appingedam)",
  identifier: "fc749565-1fe9-42f0-920a-3b4e718d62f9",
  staticDataUrl: "https://npropendata.rdw.nl/parkingdata/v2/static/fc749565-1fe9-42f0-920a-3b4e718d62f9",
  limitedAccess: false,
  staticDataLastUpdated: 1636513302
``` 

You could quickly take a look into the object by clicking on the static data url. This provides a lot of information about the garage.

![parking data](img/parkingdata.png)

I needed the parking capacity and the province. There were multiple objects nested in each to find the province. 

You could only find the capacity through the `specifications` object. If it wasn't there, you were unlucky and had to go on to the next garage.

You could find the province via `accessPoints`, it could contain another object named `accessPointAddress` that contained `emailAddresses` and in that object you could eventually find a province. There were times that `accessPoints` was empty or didn't even exist.

After cleaning the data, I came with 910 objects. These contained the following:

```js
//example of first object in the array
0: {
    capacity: 22,
    id: "fc749565-1fe9-42f0-920a-3b4e718d62f9",
    name: "P+R Station Appingedam (Appingedam)",
    province: "Groningen"
}
```

I then saved these objects in a JSON file and uploaded this to git gists. 

# Transforming the data in D3 and React

Each time you change the view of my barchart, it will run a separate function to transform the data it fetched. 

To calculate the total capacity of parking garages per province I used this:

```js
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
```

Transforming the data to average capacity per province:

```js
      //calculate average parking capacity of each province
      const average = d3collection.nest().key(function (d) { //with .key you create for each unique element a key, so we should get 12 provinces
          return d.province
        })
        .rollup(function (d) { //with .rollup you take all the individual values 
          // eslint-disable-next-line 
          // then return the average capacity per province
          return d3.mean(d.filter(d => d.province === d.province), d => d.capacity)
        }).entries(data) //the data we are using
        .sort((a, b) => d3.descending(a.value, b.value)) //then sort
  
      return average
```

Transforming the data ro show the parking garage with the highest capacity per province:

```js
      //get the parking garage with the highest capacity per province
      const highest = d3collection.nest().key(function (d) { //with .key you create for each unique element a key, so we should get 12 provinces
          return d.province
        })
        .rollup(function (d) { //with .rollup you take all the individual values 
          // eslint-disable-next-line
          // return the highest capacity value 
          return d3.max(d.filter(d => d.province === d.province), d => d.capacity)
        }).entries(data) //the data we are using
        .sort((a, b) => d3.descending(a.value, b.value)) //then sort
      console.log(highest)
      return highest
```

### References

D. (2021, December 1). Grouping and summing data using d3.nest. D3 Noob. Retrieved December 1, 2021, from http://www.d3noob.org/2014/02/grouping-and-summing-data-using-d3nest.html