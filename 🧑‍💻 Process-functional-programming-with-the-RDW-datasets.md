# Process functional programming with the RDW datasets

# Intro

First of all I am a novice when it comes to programming. I created a file named rdw.js. I then started to write out what I needed for functional programming. For this course I will be using the dataset from RDW. Since my concept is about parking capacities and location, it is crucial to know exactly which parking garage I am working with and where it is. Also, since I keep getting rate-limited I will show how I would fetch data from an API but I can't really show you in real time.

I divided my process in three plans. In each plan my goal is to completely clean my data the way I want and how it should be. To keep it short: In plan 1 I realised that I might have been using the wrong datasets so I switched to step 2. In plan 3 2 I made use of the correct datasets but there have been a lot of challenges while trying to clean the data. I also didn't use .map and .filter in step 2 and made me once again realize that I needed to recode everything from scratch again. In plan 3 I tried my utmost best to program functionally which worked out as I planned to.

### Table of contents
1. [First plan](#First-plan)
2. [Second plan](#Second-plan)
3. [Third plan](#The-third-plan)
4. [Reflection](#Reflection)

## Connecting to an API

Here I will show how to connect to an API. By fetching the data asynchronously you can load all data. The reason that you fetch async, is that you have to wait finish downloading all the data before you can use it. 

```jsx
const url = 'https://npropendata.rdw.nl/parkingdata/v2/'

const cors = 'https://cors-anywhere.herokuapp.com/'

// Getting garage ID so I can look up its unique identifier. I will also get the parkingspots from this API.
const data = getData(cors + url)
	.then(data => {
		// Get unique ID of garage
		const myData = filterData(data, 'identifier')
		console.log('identifier', myData);

		return myData
	})
console.log(data)
```

```jsx
async function getData(url) {
	const response = await fetch(url)
	const data = await response.json()
	return data
}
```

Then I wanted to filter a specific property from this URL. In this case the unique identifier from the garage. I later can paste this identifier after [https://npropendata.rdw.nl/parkingdata/v2](https://npropendata.rdw.nl/parkingdata/v2) so I can retrieve the information of that specific garage.

During the fetching I encountered a problem. With the help of Laurens' lecture I could quickly go on with fetching data.

![https://i.imgur.com/UwGELxl.png](https://i.imgur.com/UwGELxl.png)

```jsx
const filterData = (data, column) => {
	return data.ParkingFacilities.map(result => result[column])
}
```

# First plan

## Datasets

First I looked for the datasets I needed:

Here I can find an unique ID together with the area ID.

[Open Data Parkeren: PARKEERGEBIED | Open Data | RDW](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKEERGEBIED/mz4f-59fw)

In this dataset I can find the parking capacity of each parking garage. By using the area ID I had found in the first dataset, I could link these garages together with the unique ID.

[Open Data Parkeren: SPECIFICATIES PARKEERGEBIED | Open Data | RDW](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s)

In this dataset I found the location of each parking garage. It's the value 'Organization'.

[Open Data Parkeren: Index Statisch en Dynamisch | Open Data | RDW](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-Index-Statisch-en-Dynamisch/f6v7-gjpa)

---

## Reaching my goal

Now that I had my datasets my vision was *kinda* clear. So I divided my code in steps

1. Get area ID + parkingspots from the parking area dataset.
2. Compare Area ID with the dataset that has UUID's
3. Check if Area ID matches with UUID
4. If match, find location in the last dataset.
5. Sort garage based on province
6. Calculate the average of these parking capacities per province.

## Diving into the code

While coding I noticed that the entries per dataset were different. I wanted a dataset that contained everything

I started to doubt myself if I was really sure that I got all the parking garages with a capacity and the location of it. I started noticing that I could find more information about the parking garage at my last dataset. I looked for another way to reach my goal. 


# Second plan

Apparently I could get the static parking data from one of my datasets. When opening [https://npropendata.rdw.nl/parkingdata/v2](https://npropendata.rdw.nl/parkingdata/v2) I could find a lot of entries and then I realized I found the UUID of each parking garage. There was also a link with more information about the garage in the object. This made me realize that I didn't need these three datasets but only [https://npropendata.rdw.nl/parkingdata/v2](https://npropendata.rdw.nl/parkingdata/v2). Laurens and the other classmates also started noticing that you could play with this huge dataset and this made me more confident about ditching the three datasets and using only this one.

Although *there was one problem.* This list contains about 8000 objects so I needed to extract all this data from the API. After trying to get all the information, I got rate limited real quick and had no access to the API anymore. I had no idea how to do this but luckily Sam had already thought of this. So I downloaded this map full of separate json files. I also downloaded the json file at [https://npropendata.rdw.nl/parkingdata/v2](https://npropendata.rdw.nl/parkingdata/v2) since I needed the unique identifier. With these datasets  I finally could begin my journey.

## Reaching my goal (for real this time but actually not)

Now that I had 2 datasets and that they had the same length, I started thinking of a plan to get all the data I need.

[https://npropendata.rdw.nl/parkingdata/v2](https://npropendata.rdw.nl/parkingdata/v2) looks like this:

![https://i.imgur.com/tISOUvS.png](https://i.imgur.com/tISOUvS.png)

### Getting the unique ID of the garage

Since I downloaded this json file I made use of require()

```jsx
const jsonData = require('./v2')
```

This way I could make use of the json file. The next step was to get all the identifiers from this dataset.

```jsx
function getId() {
	console.log('getting ID..')
	for (let i = 0; i < jsonData.ParkingFacilities.length; i++) {
		garageId.push(jsonData.ParkingFacilities[i].identifier)
	}
}
```

Here I pushed all the identifiers in one array named garageId. This way I can look for the garage in the other dataset.

### Getting all the data from the garage using the ID

```jsx
const getParkingId = require('./dummyData/' + garageId[i])
```

I made use of a for-loop which then will go through all the identifiers in the garageId array. Since each object was in a separate json file I had to use require() this way.

### Getting the parking capacity data

I have spent a lot of time trying to get this piece of code work. You could find the parking capacity within the 'specifications' value. I made a for loop and then checked for each object if they had 'specifications'.

```jsx
const check = getParkingId.parkingFacilityInformation.hasOwnProperty('specifications')
```

The biggest problem I encountered was that not every object contains the same value. For example it could be possible that the object has a 'specifications' object but there's nothing inside. When I started to check it was important to know that the object had a 'specifications' value. I finally found a way to check it and I did it like this. The push was only to check if my if-statement really was working.

```jsx
if (check) {
			// console.log('garageId', garageId[i], i, 'has a specification')
			if (getParkingId.parkingFacilityInformation.specifications[0] === null || getParkingId.parkingFacilityInformation.specifications[0] === undefined) {
				// console.log('logging id: ', garageId[i])
				// console.log('yeeeeeeeeet')
				garageCap.push(String('it dont work like this'))
```

If there was a capacity property available, it would push the parking capacity to the array.

```jsx
} else if (getParkingId.parkingFacilityInformation.specifications.hasOwnProperty('capacity') == true) {
				// console.log('logging id: ', garageId[i])
				// console.log('reeee')
				const getCapacity = getParkingId.parkingFacilityInformation.specifications[0].capacity
				garageCap.push(getCapacity)
```

Basically, if I couldn't find a capacity it should've pushed a string with 'it don't work like this'. Now that I have the parking capacity together with the unique ID, I also wanted to find out what the location of each garage was.

### Getting the location of each garage

Here I also used the ID's stored in garageId. Checking the province was a bit trickier than I thought. The province is findable in as well as the 'operator' property as the 'accessPoints' property. I think that the operator means that this person is the boss of this garage. This could be the address of the operator but I am not quite sure about that. What's important to me, is that I could find a province. I don't think that an operator lives in Groningen and will operate a garage in Noord-holland so I just took the province from that spot if it wasn't available at 'accessPoints'. The 'accessPoints' property is *I think* the real location of the parking garage. So the first thing to check was if 'accessPoints' was available. Just like at getting the parking capacity, I also made use of for loops.

```jsx
const getParkingId = require('./dummyData/' + garageId[i])
		const checkOp = getParkingId.parkingFacilityInformation.hasOwnProperty('operator')
		const checkAp = getParkingId.parkingFacilityInformation.hasOwnProperty('accessPoints')

		if (checkOp || checkAp) {
			// console.log('garageId', garageId[i], i, 'is being checked now')
			if (getParkingId.parkingFacilityInformation.operator.administrativeAddresses === undefined || getParkingId.parkingFacilityInformation.operator.administrativeAddresses[0] === null) {
				// console.log('logging id: ', garageId[i])
				// console.log('yeeeeeeeeet')
				garageProvince.push(String('it dont work like this'))
			} else {
				// console.log('logging id: ', garageId[i])
				// console.log('ye boi')
				const getProv = getParkingId.parkingFacilityInformation.operator.administrativeAddresses[0].province
				garageProvince.push(getProv)
			}
```

### Storing all data in one array

Now that I have all the data I need, I put them all in one array.

```jsx
function storeData() {
	console.log('storing id, capacities and province in allData..')
	for (let i = 1; i < garageId.length; i++) {
		allData.push({
			id: garageId[i],
			capacity: garageCap[i],
			province: garageProvince[i]
		})
	}
}
```

### Filtering on province

Now that all the data is in one array, I wanted to filter based on province.

```jsx
function filterProv(prov) {
	console.log('filtering on province..')

	function filterIt() {
		for (let i = 0; i < allData.length; i++) {
			if (allData[i].province === undefined || allData[i].province.includes(prov) == false) {
				allData.splice(i, 1)
				// console.log('yeeting', allData[i])
			} else {
				// if the correct province is found, do nothing
				// console.log('u good', allData[i])
			}
		}

	}
```

I gave the parameter 'prov'. This means that I gave a value that is a province. For example: Groningen. I would then call the function by doing filterProv('Groningen'). It would then remove all objects that didn't contain Groningen.

After I got all the garages from Groningen, I wanted to check if every object has garage capacity\

```jsx
function cleanProv(cleanedArray){
	console.log('cleaning province..')

	function filterIt() {
		for (let i = 0; i < cleanedArray.length; i++) {
			if (cleanedArray[i].capacity === undefined) {
				cleanedArray.splice(i, 1)
			} else {
				//do nothing
			}

		}
	}

	cleanedArray.filter(filterIt)

	return cleanedArray
}
```

Here there will be checked if there is a parking capacity available. If the value is undefined, the object should be removed.

### Ratelimited for life

I made a dumb mistake and I accidently requested somewhere around 9000 times for data. Each request was a request for a unique element and so I got instantly ratelimited. The reason I requested so much data was, that I first took all the unique ID's from one dataset. This sums up for about 9000 ID's and I needed all 9000 elements for my concept. Now that I couldn't retrieve data I had a problem... But luckily Sam (from my support group) downloaded a complete dataset from RDW. The only thing I had to so was look for the object I wanted through passing on the ID's.

![https://i.imgur.com/jggNppf.png](https://i.imgur.com/jggNppf.png)

This is how the raw data looked like

### Not being able to use require() in browser

Since I was running all my code locally *and* also not via a browser, this meant that I couldn't use require. I have tried Browserify and Babel but I just couldn't get it working. 

![image](https://imgur.com/a/iDCZqjn)

The biggest problem was that I couldn't look up separate json files. I had 8000 of them and I needed them all. So what I did was put all data in one json file. 

### Realizing that I didn't fully program functionally

I quickly realized that I was using a lot of code to clean and filter my data. I was just using for loops here and there together with pushing data into arrays. I had to use .map, .filter the right way. So I started rewriting my code in a complete new file since this code is still usable. I made a new file named newRDW.js. In this file I want to correctly make use of .filter and .map. And also use it a lot more.

# The third plan

With having the focus laid on functional programming, I made sure I made as most use of pure functions as I could.

### Setting up the code

I wasted a lot of time because of the mistakes I made, I couldn't do the first oral exam since I knew I wouldn't make it. We were already in the first week of frontend-data and I didn't have the data to code the visualisation. This meant I was really behind with code so I had to make up for it really quickly.

The first important step was to think about what I wanted to do with my code:

 **Step by step what I was going to code**

- First load all data locally (since I was ratelimited)
- Get garage ID
- Use garage ID to look into the huge dataset Sam provided and the put data in one array with map()
- Filter based on if the object contains a garage capacity
- Filter based on if the object contains a province name
- And then map again to get only the correct data
- Export the data as a json file so I can use it for my dataviz

### Loading the local data

I loaded that data in two ways. One was via a global variable named data. And the other one was in a function. I will show the other function later on.

```jsx
const data = require('./v2.json')

const garageId = data.ParkingFacilities.map(getId)

function getId(data) {
	return data.identifier
}

```

I first retrieved the ID from the data variable and then went on to look for each garage with this unique identifier through require() since I had everything stored locally. 

### Getting the garage ID

```jsx
const data = require('./v2.json')

const garageId = data.ParkingFacilities.map(getId)

function getId(data) {
	return data.identifier
}
```

I got a huge dataset that contains all unique garage ID's from RDW. to access all unique data from each garage I needed that element.

### Put all the data in one array with map

Thanks to Sam I could go on with finding the data I needed. Now that I have all unique ID's I can look the up in the local dataset and put the in an array. I am still to this day ratelimited and I am not sure if I will ever be able to fetch again from RDW haha

![https://i.imgur.com/jggNppf.png](https://i.imgur.com/jggNppf.png)

This is how the raw data looked like

```jsx
const garages = garageId.map(retrieveGarageData)

function retrieveGarageData (data){
	const entry = require('./dummyData/' + data + '.json')
	return entry
}
```

### Applying the garage capacity filter

I needed to know which elements contained garage capacity so I wrote some code with filter(). This work contains **a lot of trial and error based work**. There were a lot of inconsistencies in the dataset so I had to find out how to filter out all the bad stuff.

```jsx
const garages = garageId.filter(getCapacity)

function getCapacity(data){
	const check = data.parkingFacilityInformation.hasOwnProperty('specifications')

	if (check) {
		if (data.parkingFacilityInformation.specifications[0] === null) {
			//do nothing
		} else if (data.parkingFacilityInformation.specifications[0].hasOwnProperty('capacity') == true) {
			// console.log('it works')
			const getCapacity = data.parkingFacilityInformation.specifications[0].capacity
			return getCapacity
		}
	}
}
```

### Applying the province name filter

Just like when applying the garage capacity filter, it took a lot of time to come up with this piece of code.

```jsx
const garages = garageId.filter(getProvince)

function getProvince(data) {
		const checkAp = data.parkingFacilityInformation.hasOwnProperty('accessPoints')

	if (checkAp) {
		if (data.parkingFacilityInformation.operator.administrativeAddresses === undefined || data.parkingFacilityInformation.operator.administrativeAddresses[0] === null) {
			//do nothing
		} else {
			// console.log('found it')
			const getProv = data.parkingFacilityInformation.operator.administrativeAddresses[0].province
			return getProv
		}
	}
}
```

### Mapping the the data

Now that everything has been filtered, I can put all this data in one array. This gives me 911 elements.

```jsx
const garages = garageId.map(mapData)

function mapData(data){
	return {
		name:data.parkingFacilityInformation.name,
		id: data.parkingFacilityInformation.identifier,
		province: data.parkingFacilityInformation.operator.administrativeAddresses[0].province,
		capacity: data.parkingFacilityInformation.specifications[0].capacity
	}
}
```

If I wouldn't use the filters beforehand, I would get 810 elements instead of 911. So I knew my filters were doing something.

### Exporting the data as a .json

Now that I got my array as how I wanted, I can export this as a json file and work on my dataviz.

```jsx
convertJSON(garages)

function convertJSON(data){
	const convert = JSON.stringify(data)
	fs.writeFile('garages.json', convert, () => {
		console.log('saved')
	})
}
```

I also noticed that I had 13 provinces instead of 12. After closely checking my json file, there was one element that contained 'Noord-brabant' without the dash inbetween, so I removed that one.

```jsx
function checkDash(data){
	for (let i = 0; i < data.length; i++) {
		if(data[i].province == 'Noord Brabant'){
			data.splice(i, 1)
		}
	}
}
```

# Reflection

I learned what pure functions actually are and how I write them. I also learned that I didn't have to use for-loops anymore and just could rely on .filter and .map. I am a really slow learner when it is about coding but in the end it was a challenging, but fun journey. Unfortunately I spent too much time on cleaning my data the correct way and that made me miss all my oral exams. I didn't have any data to use my dataviz for and because of that my progress during these weeks got really rough.