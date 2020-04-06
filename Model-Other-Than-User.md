Pay 2.1 now supports polymorphic billable models which allows you to have multiple models in the same application that can make payments and subscribe.

You can simply run the Pay generator to create a migration to add the Billable fields to the model and insert the Pay::Billable module include into the class.

```
rails g pay Account
```