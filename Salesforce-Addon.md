From your Flows, you can query any Salesforce object within one simple line of code.
You'll get the data on a JSON format.

`$resultSalesforce = $this->getSalesforce()->getData()->query('SELECT Name FROM Account LIMIT 1');`

[>> How to create a flow](https://github.com/Sylpheo/skyflow.io/wiki/Create-your-first-flow)

[>> SOQL reference guide](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/)