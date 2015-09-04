# Event >> Salesforce query

## Setup your external event
* Create a Flow & declare it on the UI
* Create an event on the UI and map it to this flow
* Get your Skyflow token from the Home page. Copy it.
* From any website you can send an event + JSON data using the skyflow API.

## Get some data back from Salesforce
* In your Flow php script implement the event($jsonData) method

		public function event($jsonData)
	    {
	        //use the JSON
	    }

* Parse the JSON to get the parameters (for example an email address)
* Query Salesforce for details about this contact
	        $resultSalesforce = $this->getSalesforce()->getData()->query('SELECT Name FROM Contact...');

* Trigger anything on your side

### Want to do more? 
[Use ExactTarget to trigger newsletter subscription](https://github.com/Sylpheo/skyflow.io/wiki/%23Use_case_2-Trigger-on-ExactTarget)