## Fetching RDW data with API
I read the [documentation](https://dev.socrata.com/foundry/opendata.rdw.nl/adw6-9hsg) on working with this API first.
It said I first had to sign up for an app token, so I did. (Like a good dog 🐶)
After I created an account and generated an app token I went back to the documentation.
You have 2 options to fetch the data:
1. Using an options object
2. Just paste the options like queries into the URL

For simplicity, I chose option 2.
I already know the concepts of the [.fetch() native API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

So I wrote a simple snippet for fetching this data:

```js
fetch('https://opendata.rdw.nl/resource/adw6-9hsg.json?$$app_token=MYAPPTOKENHANDSOFF') // fetch the dataset
.then(response => response.json()) // parse it to .json()
.then((data) => {
	console.log(data); // log the array of data
	data.forEach((dataObject) => { // loop through this array
		document.querySelector("body").insertAdjacentHTML("afterbegin", `<span>${dataObject.usageid}</span>`); // insert data into HTML
	})
});
```
Output:
![Output of RDW data](https://user-images.githubusercontent.com/58043913/97000567-2dc1eb00-1537-11eb-982c-cc6c60b4851e.png)

Yeeyy, it works!🎉 (duh..)

### Evaluation
I've worked with the `.fetch()` API before, so this was not new to me. But it's good I investigated this API.
I think the API is very easy to work with, with 3 lines of code you have received the basic data.