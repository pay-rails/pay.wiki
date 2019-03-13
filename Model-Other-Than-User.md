It's entirely possible that you could be using Pay with a model _not_ named `User`. That won't be a problem, except with migrations. To use Pay, you include `Pay::Billable` on the ActiveRecord model that is _subscribable_. However, your migrations are by default set to add fields to a database table named `users`.

## If you haven't installed migrations
If you haven't run `bin/rails pay:migrations` you're in good shape! Continue on to creating the initializer. 

## If you have installed migrations
* Run `rake db:rollback` until the pay migrations are no longer in your database
* Remove the two migrations Pay created
* Create the initializer and re-install and re-run migrations

## Create The Initializer

Create an initializer file `config/initalizers/pay.rb` 

```ruby
Pay.setup do |config|
  # Make the billable class the same name as your ActiveRecord model
  config.billable_class = "User"
  # Make the billable table the same name as your ActiveRecord table name for the model
  # This is optional. 
  # Once you update the billable class, the table name will use the ActiveRecord inflected table name
  config.billable_table = "users"
end
```