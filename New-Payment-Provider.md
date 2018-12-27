# Adding a New Payment Provider
Pay's design allows for an unlimited number of providers to be supported. We welcome pull requests to help make Pay accessible to many developers.

Each processor is broken down into 3 files:

* Billable - `lib/pay/PROCESSOR/billable.rb` - for handling customer functionality
* Subscription - `lib/pay/PROCESSOR/subscription.rb` - for subscription functionality
* Charge - `lib/pay/PROCESSOR/charge.rb` - for charge/transaction functionality

An example is available by looking at the Stripe module at `lib/pay/stripe/`

## The Process
### Add your processor's module 
This file should be added as `lib/pay/PROCESSOR/billable.rb`

The module should follow the following namespacing:
```ruby
module Pay
  module Billable
    module YourProcessor
      ...
    end
  end
end
```

### Implement the following API
When using Pay, the core functionality is inserted when the `Pay::Billable` module is included into an ActiveRecord model. An example of a commonly used model for this functionality is a `User` model. A `User` should have a `Subscription`.

The model uses the object's `processor` attribute to delegate method calls to the appropriate module. 

For the following API let's pretend you're implementing a payment provider named Bluth. If you wanted to use the Bluth provider, the `processor` attribute would be set to `bluth` on the `Pay::Billable` ActiveRecord Model.

#### `bluth_customer`
* No arguments
* Returns an object respresenting Bluth customer data

If a `processor_id` exists, it should retrieve the Bluth customer record.

If no `processor_id` exists, it should create the customer with Bluth **and** call `update` to update the `processor` and `processor_id` in the database.

`update(processor: 'bluth', processor_id: bluth.id)`

#### `create_bluth_subscription(name, plan)`
* Two arguments:
  1. Name
  2. Plan
* Returns an object representing Bluth subscription data

It should create the subscription with Bluth for the `plan` provided as an argument.

It should call `create_subscription` with:
  1. The created subscription
  2. The name of the processor
  3. The name passed into the method
  4. The plan passed into the method
  5. Optional: The quantity

An example would look like:
```ruby
create_subscription(bluth_subscription, 'bluth', name, plan, 1)
```

#### `update_bluth_card(token)`
* One argument:
  1. A card token the provider can understand
* Returns a boolean

Once the card is updated with Bluth, it should call `update_card_on_file(card)` with a card object that responds to the following methods:
  * `brand`
  * `last4`
  * `exp_month`
  * `exp_year`

#### `bluth_subscription(subscription_id)`
* One argument:
  1. The subscription id with Bluth
* Returns object representing Bluth subscription data

If you've made it this far, this is the easiest one! It should just return the subscription from the Bluth.

### Wrapping Up
Please make sure to test all the methods you've created. A pull request will not be accepted without tests. If you need an example of how Stripe is tested in Pay, check out `test/pay/billable/stripe_test.rb` 