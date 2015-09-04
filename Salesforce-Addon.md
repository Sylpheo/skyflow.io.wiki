From your Flows, you can query any Salesforce object within one simple line of code.
You'll get the data on a JSON format.

`$resultSalesforce = $this->getSalesforce()->getData()->query('SELECT Name FROM Account LIMIT 1');`