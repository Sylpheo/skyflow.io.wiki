Reference class: `ExactTarget` 
_(deprecated -- new method soon available)_

_Reference methods:
public function __construct($app, $client);
loginByApi(Application $app);
retrieveCreateSubscriber();
sendTriggeredSend($trigger);
retrieveSubscriber();
upsert($props, $attributes);_

### Example: Add a subscriber & trigger an email

            $exacttarget = $this->app['exacttarget'];
            $myclient = $exacttarget->client;
            $responseSub = $exacttarget->retrieveSubscriber();
            $props = array('EmailAddress' => $email, 'SubscriberKey' => $email);
            $attributes = array('LastName' => $lastName, 'FirstName' => $firstName);
            $upsert = $exacttarget->upsertSubscriber($props, $attributes);
            $trigger = 'merci';
            $results = $exacttarget->sendTriggeredSend($trigger);
