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

If you are simply seeding the database with the data in your `seeds.rb` file, simply run

    bundle exec rake db:seed

If you intend to reset your database (this will delete all existing data), read on to the next session.

### Resetting the database on local development environment 

Stop the Rails server and reset the database by dropping it and re-creating it from scratch:

    bundle exec rake db:drop
    bundle exec rake db:create db:migrate db:seed
    rails server

Refresh your web browser. You should see that all data has been reset. 

An alternative approach is to stop the Rails server, run `bundle exec rake db:reset`, and restart the Rails server. More information on various database lifecycle management options can be found [here](http://stackoverflow.com/a/10302357)

NOTE: Because `sessions_controller` automatically detects the presence of an `order`, and creates one if absent, there should be a seamless migration. However, dropping and re-creating your database means that all existing data would be removed.

---

### Resetting the database on Heroku

**New Heroku app**: If you're seeding the database after creating a new Heroku app, simply run:

    heroku run rake db:migrate db:seed --app $YOUR_HEROKU_APP_NAME
    heroku restart --app $YOUR_HEROKU_APP_NAME

**Existing Heroku app**: If you're dropping and creating a new database (existing data will be lost!), use the `heroku pg:reset` command instead.

1. Find out the URL to your Heroku Database:

        heroku config --app $YOUR_HEROKU_APP_NAME

2. Look for a config variable of the form `HEROKU_POSTGRESQL_$COLOR_URL` or `DATABASE_URL`. Your database name is the config variable name up to the `_URL` portion, i.e. either `HEROKU_POSTGRESQL_$COLOR` or simply `DATABASE`

3. Re-provision a new database on Heroku, migrate the database schema and add seed data:

        heroku pg:reset --app $YOUR_HEROKU_APP_NAME $YOUR_DATABASE_NAME
        heroku run rake db:migrate db:seed --app $YOUR_HEROKU_APP_NAME
        heroku restart --app $YOUR_HEROKU_APP_NAME

4. If you run `heroku open`, a web browser should open up and load your Heroku app with the newly seeded data.