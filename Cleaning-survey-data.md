### Introduction
In the first part of this _Information Design_ project the students filled in a survey with all sorts of questions. This survey generated a sheet with all the answers.
A classmate converted this into a .json file so we can easily work with this data with JavaScript. 🤗

## Cleaning the data
I've set up a small [NodeJS](https://nodejs.org/en/) server with [Express](https://www.npmjs.com/package/express).
After that I set up the necessary files:

![Project structure folder](https://user-images.githubusercontent.com/58043913/96995269-3b26a780-152e-11eb-9177-c93074478419.png)

### Color codes
There is this column that describes the eye color of the students. The data is in different formats; _#XXX, XXX, RGB(X,X,X), Blue_
So I have to format this data to one steady and consistent format.

First I get all the data and loop over it:

```js
data.forEach((student) => {
 console.log(student)
}

// output => {geboortedatum: "X", geboorteplaats: "X", hoeveelheidBroers: "X", hoeveelheidZussen: "X", hoeveelheidOomsEnTantes: "X", …} all the objects with the data of the students
```

Now I want to get all the eye colors.

```js
data.forEach((student) => {
 console.log(student.oogKleur);
}
```
Output:

![Eye colors output](https://user-images.githubusercontent.com/58043913/96996338-fdc31980-152f-11eb-904f-a734857b6086.png)

You see that there are different formats.
So then it was up to me to clean this data.

First replacing the dots and then removing spaces
```js
student.oogKleur = student.oogKleur.replace(".", ","); // remove all dots (for example: RGB(0.0.0) => RGB(0,0,0)) 
student.oogKleur = student.oogKleur.replace(" ", ""); // remove all unwanted spaces (for example: # xxx => #xxx)
```

After that I have to convert the, in Dutch, written colors to hex codes:
```js
student.oogKleur = student.oogKleur.toUpperCase(); // convert everything to uppercase for checks
if (student.oogKleur === "BRUIN") { // if bruin, convert to hex code brown
	student.oogKleur = "#8A7444";
} else if (student.oogKleur === "BLAUW") { //if blauw, convert to hex code blauw
	student.oogKleur = "#4266f5";
} else if (student.oogKleur === "LICHTBLAUW") { // ^^
	student.oogKleur = "#61d9fa";
} else if (student.oogKleur === "GROEN") { // ^^
	student.oogKleur = "#269600"
}
```
I could write this long if-else statement as a conditional (ternary) operator, but this is better for readability.

I saw color codes that were intended to be hex color codes, but didn't have the '#'.
```js
if (student.oogKleur[0] != "#" && student.oogKleur[0] != "R") { // if intend is a hex code but doesn't have # and if first letter isn't "R" for RGB(A)
	student.oogKleur = [student.oogKleur.slice(0, 0), "#", student.oogKleur.slice(0)].join(""); // first slice the data at the beginning and add the "#" to the first index place
}
```

***

And that's it for cleaning the eye colors! Now all the color codes are formatted correctly for the browser to read them.

![Correct formatted color codes](https://user-images.githubusercontent.com/58043913/96996949-12ec7800-1531-11eb-9855-7cb341948a6a.png)

### Birthplace
There is also a column with everyone's birthplace. This one is veerryy messy.

These are some of the ways the coordinates were formatted:
1. "52°17'39.2""N 4°57'30.3""E"
2. (51.8878996. 5.6032180)
3. 52.343059. 4.866655

I wanted all the coordinates to be formatted like this: 52.228947, 5.230462 (lat, long)

First I have to check on empty entries and change these to a default coordinate:
```js
if (coordinate === "") { // if entry is empty
	coordinate = "0.0000000, 0.0000000";
}
```

I started with option 1[DMS](http://gsp.humboldt.edu/OLM/Lessons/GIS/01%20SphericalCoordinates/Reporting_Geographic_Coordinates.html)


I did not know how DMS coordinates worked, so I've bravely [googled it](https://www.latlong.net/degrees-minutes-seconds-to-decimal-degrees)🥇 

_"Yes, yes, alright show me the codeeeee"_:

```js
if (coordinate.includes(`°`) && coordinate.includes(`"`)) {} // if the coordinate includes the degree symbol and includes a quotation mark, it is option 1
```

Now I want to split the lat and the long.
```js
let coordinateSplitted = coordinate.split(" "); // "52°17'39.2""N 4°57'30.3""E" a space splits these lat and long from each other
let dmsLat = coordinateSplitted[0];
let dmsLng = coordinateSplitted[1];
```

After that, I want to remove the degree symbol and the quotation marks, parse the strings to numbers and divide the minutes by 60 and the seconds to 3600 to convert DMS to my wanted format:

```js
let latDeg = parseFloat(dmsLat.split("°")[0].replace(/"/g, ""));
let latMin = (parseFloat(dmsLat.split("°")[1].split("'")[0])) / 60;
let latSec = (parseFloat(dmsLat.split("°")[1].split("'")[1].split('"')[0])) / 3600;

// same for the long
let lngDeg = parseFloat(dmsLng.split("°")[0].replace(/"/g, ""));
let lngMin = (parseFloat(dmsLng.split("°")[1].split("'")[0])) / 60;
let lngSec = (parseFloat(dmsLng.split("°")[1].split("'")[1].split('"')[0])) / 3600;
```

Now I need to combine these degrees, minutes and seconds and add a comma between them:
```js
let lat = latDeg + latMin + latSec;
let long = lngDeg + lngMin + lngSec;
coordinate = `${lat.toFixed(7)}, ${long.toFixed(7)}`; // lat, long. toFixed(7) for having 7 decimals
```

That was it for converting option 1, DMS!

For option 2 I used regEx to remove spaces and the brackets:
```js
coordinate = coordinate.replace(/[ ()]/g, ""); // the characters in between the square brackets[] are getting replaced by ""(nothing). So it removes the spaces and brackets.
```

Now on to option 3, changing the dot separator to a comma:
```js
if (coordinate[10] === ".") { // check the dot separator
	coordinate = `${coordinate.substring(0, 8)}, ${coordinate.substring(9)}`; // split the coordinate with .substring() where the dot begins, add a comma in between and combine the splitted parts
} else if (coordinate[11] === ".") { // check the dot separator
	coordinate = `${coordinate.substring(0, 9)}, ${coordinate.substring(10)}`; // split the coordinate with .substring() where the dot begins, add a comma in between and combine the splitted parts

} else if (coordinate[12] === ".") { // check the dot separator
	coordinate = `${coordinate.substring(0, 10)}, ${coordinate.substring(11)}`; // split the coordinate with .substring() where the dot begins, add a comma in between and combine the splitted parts
}
```

Now I converted most of the coordinates to my wanted format.

There are also coordinates that are not complete. They are missing the long part for example, I still have to clean those up.
One entry contained a written place, and one DMS entry was not complete. I've changed these to _0.0000000, 0.0000000_ with:

```js
if (/['"°NE()a-zA-Z]/.test(coordinate)) { // check with regEx if there are entries with DMS characters or just regular letters. The .test() method is especially for checking regEx matches
	coordinate = "0.0000000, 0.0000000"; // change these to this default coordinate
}
```

## Sources
1. [https://nodejs.org/en/](https://nodejs.org/en/)
2. [https://www.npmjs.com/package/express](https://www.npmjs.com/package/express)
3. [https://www.latlong.net/degrees-minutes-seconds-to-decimal-degrees](https://www.latlong.net/degrees-minutes-seconds-to-decimal-degrees)