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
