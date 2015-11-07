## Database Seeding

Common use case in web applications to seed the database to ensure that it starts with a known and consistent state, e.g. an e-commerce application's product catalogue, a travel website's catalogue of travel destinations, hotel rooms, etc.

Enabling the user to restore the initial state of an application's database makes it simple and consistent to revert to a 'known state' whenever the application is downloaded for the first time and/or restored in the event of server failure.

This ensures that development and production environments are consistent, and reduces the need to manually enter data.

----

Create seed data for your database by adding the following code to `db/seeds.rb`:

    # db/seeds.rb
    
    Product.create(title: "Oranges", price: 2.99, description: "Bag of 6 Valencia oranges", image_url: "oranges.jpg", stock: 100)
    Product.create(title: "Arugula", price: 2.49, description: "Arugula", image_url: "arugula.jpg", stock: 100)
    Product.create(title: "Broccoli", price: 5.59, description: "Broccoli", image_url: "broccoli.jpg", stock: 100)
    Product.create(title: "Carrots", price: 2.50, description: "Carrots", image_url: "carrots.jpg", stock: 100)
    Product.create(title: "Cucumber", price: 2.00, description: "Cucumber", image_url: "cucumber.jpg", stock: 100)
    Product.create(title: "Eggs", price: 4.00, description: "Pack of 6 eggs", image_url: "eggs.jpg", stock: 100)
    Product.create(title: "Green Apples", price: 3.00, description: "Pack of 4 green apples", image_url: "green_apples.jpg", stock: 100)
    Product.create(title: "Green Grapes", price: 4.50, description: "1 bunch of green grapes", image_url: "green_grapes.jpg", stock: 100)
    Product.create(title: "Milk", price: 2.49, description: "1 carton of milk", image_url: "milk.jpg", stock: 100)
    Product.create(title: "Purple Grapes", price: 4.99, description: "1 bunch of purple grapes", image_url: "purple_grapes.jpg", stock: 100)
    Product.create(title: "Romaine", price: 3.50, description: "Romaine", image_url: "romaine.jpg", stock: 100)
    Product.create(title: "Swiss Cheese", price: 9.99, description: "100g of Swiss Cheese", image_url: "swiss_cheese.jpg", stock: 100)

NOTE: Change/enter seed data as you wish in the `db/seeds.rb` file - this approach makes it easy to create large data-sets.

Stop the Rails server and reset the database by dropping it and re-creating it from scratch:

    bundle exec rake db:drop
    bundle exec rake db:create db:migrate db:seed
    rails server

Refresh your web browser. You should see that all data has been reset. 

Alternatively, the above can be achieved by stopping the Rails server, running `bundle exec rake db:reset`, and starting the Rails server. More information on various database lifecycle management options can be found [here](http://stackoverflow.com/a/10302357)

NOTE: Because `sessions_controller` automatically detects the presence of an `order`, and creates one if absent, there should be a seamless migration. However, dropping and re-creating your database means that all existing data would be removed.

---

Resetting the database on Heroku is done in a different manner as the `db:reset` task is not supported - Heroku apps do not have permission to drop and create databases. Use the `heroku pg:reset` command instead:

    heroku pg:reset --app $YOUR_HEROKU_APP_NAME
    heroku restart  --app $YOUR_HEROKU_APP_NAME
