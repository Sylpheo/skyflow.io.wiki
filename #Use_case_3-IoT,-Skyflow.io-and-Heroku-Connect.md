Heroku Connect is an amazing connector between a Heroku PostgreSQL db and Force.com data. It lets synchronize both sides in a couple of minutes, mapping fields and optimizing the API request, real time.

Skyflow can efficiently transfer data between Heroku and Salesforce but this does not make it a real-time database synchronisation engine. Synchronisation (Heroku Connect) and flows (Skyflow) are two different use cases, but let's figure how both tools can work together and be complementary to transform IoT events into business value.

## IoT devices to Skyflow
Objects can generate large amounts of events. Let's say 10,000 connected cars would send each minute a location to Skyflow thanks to Skyflow "event API".

## Flow process
The flow mapped to these events would need:
* Check data about the driver (a Salesforce specific object)
* Depending on this data, send a specific 1 to 1 email to the driver with ExactTarget
* In some specific cases create a new activity on Salesforce

## How to check the Driver data?
The intensity of calls will be very high. Heroku is great to scale on-demand. And then the driver data would not be checked via Salesforce addon / API, but directly into a Heroku postgreSQL database synchronized with Salesforce via Heroku Connect. 


### [>> Learn more about Heroku Connect](https://www.heroku.com/connect)