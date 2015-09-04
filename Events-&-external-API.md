## Setup events & Skyflow API

1. Create a new Event from Skyflow console interface
2. Map it to a flow from the console
3. Setup a new Skyflow Token from the console Home page

That's it, your API is ready to use:

POST on:

	https://yourskyflowapp.herokuapp.com/api/event/EVENT_NAME

Header :

	Content-Type : application/json
	Skyflow-Token : GENERATED_TOKEN

Body:

	{
		"datafield" : "data..."
		//Any JSON data
	}

This JSON will be catched by the implemented Flow method "event($jsonData)"

## How to test?
Use a tool like [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=en)