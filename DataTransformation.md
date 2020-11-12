# Data Transformations

## Getting columns

Using this function you can select specific data from a dataset using an array. The function will return an array containing an object containing the selected values.

```js
/**
 * Get multiple columns out of a dataset
 * @param {array} dataset - Array containing dataset
 * @param {array} columns - Array containing the names of the columns you want
 * @return {array} array containing values from the selected column
 */
const getColumns = (dataset, columns) => {
  return dataset.map((value) => {
    const data = {};

    for (let i = 0; i < columns.length; i++) {
      data[columns[i]] = value[columns[i]];
    }

    return data;
  });
};
```

## Linking datasets

This functions will return a location when given a certain area id. In many of the RDW datasets, you might want the location of a given parking garage but often you can only find the area id and not an actual latitude and longitude coordinates. This function is here to solve that problem.

```js
/**
 * Get locations coordinates from a given areaId
 * @param {array} dataset - Array containing dataset columns
 * @return {array} Object array containing areaId, Location and garage capacity
 */
const getLocationByAreaId = (dataset) => {
  const filePath = 'output/geoParkeerGarages.json';
  const locationData = require(`./../${filePath}`);

  // use reduce instead of map to prevent undefined values
  return locationData.reduce((result, value) => {
    const temp = dataset.find((element) => {
      return element.areaid == value.areaid;
    });

    if (temp) {
      const obj = {
        areaid: value.areaid,
        location: [value.location.latitude, value.location.longitude],
        capacity: temp.capacity,
      };

      result.push(obj);
    } else {
      // error, no match was found
    }
    return result;
  }, []);
};
```

For now, this function only get the geolocation from a given area id. I am thinking about abstracting and generalizing this function where there will be two dataset inputs and a key which you want to link the two datasets with this function will then return a new dataset.

## Data transformation in my vizualization

The data I have

```json
  // specificaties parkeergebied
[
  {
    "areamanagerid":"599",
    "areaid":"599_KRZM",
    "startdatespecifications":"20141101000000",
    "capacity":"1700",
    "enddatespecifications":"20991231235959",
    "chargingpointcapacity":"4",
    "disabledaccess":"0",
    "maximumvehicleheight":"0"
  },
  {
    ...
  }
]

// geo parkeer garages
[
  {
    "areamanagerid":"988",
    "areaid":"988_STAT",
    "location": {
      "latitude":"51.249263663",
      "longitude":"5.705462804",
      "human_address":"{\"address\": \"\", \"city\": \"\", \"state\": \"\", \"zip\": \"\"}"
    },
    "areadesc":"Parkeergarage Stationsplein (Weert)",
    "startdataarea":"20141027",
    "enddataarea":"29991231",
    "usageid":"GARAGEP"
  },
  {
    ...
  }
]
```

The data I want or need

```json
[
  {
    "areaid": "988_STAT"
    "lat": 51.249263663
    "lng": 5.705462804
    "areadesc": "Parkeergarage Stationsplein (Weert)"
    "capacity": 1700
  },
  {
    ...
  }
]
```

First I merge the 2 datasets based on there areaid using the `combineDataset()` function I made.

```js
/**
 * Combine 2 datasets based on a certain key value
 * @param {array} dataset1 - Array containing dataset
 * @param {array} dataset2 - Array containing dataset
 * @param {string} key - The value you want to link datasets with
 * @return {array} A new object with the two combined datasets
 */
const combineDataset = (dataset1, dataset2, key) => {
  return dataset1.reduce((result, value) => {
    const dataMatch = dataset2.find((item) => {
      return item[key] === value[key];
    });

    if (dataMatch) {
      for (const [key, val] of Object.entries(value)) {
        if (!dataMatch[key]) {
          dataMatch[key] = val;
        }
      }

      result.push(dataMatch);
    } else {
      // no match was found
    }
    return result;
  }, []);
};
```

I am using reduce in this function so if no match is found nothing will be returned, not even undefined

after having combined the 2 datasets I use my getcolums function to only get the values I need for my vizualization

```js
/**
 * Get multiple columns out of a dataset
 * @param {array} dataset - Array containing dataset
 * @param {array} columns - Array containing the names of the columns you want
 * @return {array} array containing values from the selected column
 */
const getColumns = (dataset, columns) => {
  return dataset.map((value) => {
    const data = {};

    for (let i = 0; i < columns.length; i++) {
      data[columns[i]] = value[columns[i]];
    }

    return data;
  });
};

// get the data
const dataKeys = ['areaid', 'lat', 'lng', 'areadesc', 'capacity'];
responseData = getColumns(responseData, dataKeys);
```
