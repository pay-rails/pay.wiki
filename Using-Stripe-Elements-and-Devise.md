## Stripe Elements & Devise
Using Pay with Stripe is a breeze when paired with [Stripe Elements](https://stripe.com/docs/elements) and [Devise](https://github.com/plataformatec/devise).

The following example will show you how to add a credit card field to Devise's new user form. When a user creates an account, they'll provide a credit card and a new subscription will be created with Stripe.

### Install Devise
1. Add `gem 'devise'` to your Gemfile
2. Run the generator: `$ rails generate devise:install`
3. Create a `User` model using devise: `$ rails generate devise user`
4. Install the Devise views: `$ rails generate devise:views`

**_Do Some Stretches_** 

### Install Pay
1. Add `gem 'pay'` to your Gemfile
2. Run the generator: `$ rails pay:install:migrations`
3. Add your private `stripe_api_key` to [`config/secrets.yml`](https://github.com/jasoncharnes/pay#stripe)
4. Add `include Pay::Billable` to `app/models/user.rb`
5. Run `$ rails db:migrate`

**_Do Some More Stretches_**

### Implement Pay, Stripe, & Devise
1. Open `app/views/devise/registrations/new.html.erb`
2. Add the following fields before the submit button:
```erb
  <div class="form-row">
    <label for="card-element">
      Credit or debit card
    </label>
    <div id="card-element">
      <!-- a Stripe Element will be inserted here. -->
    </div>

    <!-- Used to display Element errors -->
    <div id="card-errors" role="alert"></div>
  </div>

  <div class="actions">
  ...
```
3. Load the Stripe V3 javascript library. 
```html
<script src="https://js.stripe.com/v3/"></script>
```
4. Create an instance of Stripe Elements
```html
<script>
  var stripe = Stripe('your public stripe key');
  var elements = stripe.elements();

  // Create an instance of the card Element
  var card = elements.create('card');
  card.mount('#card-element');

  // Listen for Card Errors
  card.addEventListener('change', function(event) {
    var displayError = document.getElementById('card-errors');
    if (event.error) {
      displayError.textContent = event.error.message;
    } else {
      displayError.textContent = '';
    }
  });
</script>
```
5. Create the Card Token to Send to Pay
```html
<script>
  var form = document.getElementById('new_user');
  form.addEventListener('submit', function(event) {
    event.preventDefault();

    stripe.createToken(card).then(function(result) {
      if (result.error) {
        // Inform the user if there was an error
        var errorElement = document.getElementById('card-errors');
        errorElement.textContent = result.error.message;
      } else {
        // Send the token to your server
        stripeTokenHandler(result.token);
      }
    });
  });
</script>
```
6. Add the Token to the New User Form
```html
<script>
  function stripeTokenHandler(token) {
    // Insert the token ID into the form so it gets submitted to the server
    var form = document.getElementById('payment-form');
    var hiddenInput = document.createElement('input');
    hiddenInput.setAttribute('type', 'hidden');
    hiddenInput.setAttribute('name', 'user[card_token]');
    hiddenInput.setAttribute('value', token.id);
    form.appendChild(hiddenInput);

    // Submit the form
    form.submit();
  }
</script>
```
7. Add `card_token` as an allowed strong parameter to Devise in `app/controllers/application_controller.rb`. By setting the `card_token` as an allowed parameter, the model has the information it needs to create the subscription.
```ruby
class ApplicationController < ActionController::Base
  ...

  before_action :configure_permitted_parameters, if: :devise_controller?

  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:card_token])
  end
  
  ...
end
```
8. Using a callback on the `User` model, subscribing a user is easy.
```ruby
class User < ApplicationRecord
  include Pay::Billable

  after_create :subscribe
end
```
This would attempt to subscribe the customer with Stripe when creating the user record. `after_create` is part of the database transaction creating the record. If the Stripe subscription fails, the record won't be saved.

Adding subscribe as a callback works if every user creating an account on your application must be subscribed to use it. If not, you can call subscribe on a user instance as long as `card_token` is set.