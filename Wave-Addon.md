In your Flow class you can query Wave data using SAQL language.

`$resultWave = $this->getWave()->getData()->query(
            'q = load "0FbB000010E3KLS/0FcB0000000FBQLMUZ7";'
            . 'q = filter q by Email in ["my-email@gmail.com"];'
            . 'q = foreach q generate FirstName as FirstName, LastName as LastName'
        );`

Checkout the SAQL reference guide: [https://developer.salesforce.com/docs/atlas.en-us.bi_dev_guide_eql.meta/bi_dev_guide_eql/](https://developer.salesforce.com/docs/atlas.en-us.bi_dev_guide_eql.meta/bi_dev_guide_eql/)