Welcome to the skyflow.io wiki!

## Skyflow Console
Skyflow is composed of a console UI that will help you manage addons / connections to different authenticated Clouds such as Salesforce, Wave and ExactTarget.

Each addon needs to be set up with credentials associated to the core concept of "Connected Apps" for Salesforce and Wave especially. So first you'll need to create a connected app, here is the process: https://help.salesforce.com/apex/HTViewHelpDoc?id=connected_app_create.htm&language=en_US

## Skyflow developer library
Then Skyflow provides a framework to setup Flows that would use a library of services and methods to connect these clouds.
* [Salesforce](https://github.com/Sylpheo/skyflow.io/wiki/Salesforce-Addon)
* [Wave](https://github.com/Sylpheo/skyflow.io/wiki/Wave-Addon)
* [ExactTarget](https://github.com/Sylpheo/skyflow.io/wiki/ExactTarget-Addon)

[>>Create your first Flow](https://github.com/Sylpheo/skyflow.io/wiki/Create-your-first-flow)

## Skyflow Events API
Skyflow lets you setup Events mapped to your Flows.
This generates an external API for objects or external apps to push events without authentication.

[>>More about the Event API](https://github.com/Sylpheo/skyflow.io/wiki/Events-&-external-API)