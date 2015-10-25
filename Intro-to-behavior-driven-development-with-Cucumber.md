## Key concepts:

Cucumber is a test framework for behavior-driven development (BDD). It consists of [features and steps](https://cucumber.io/docs/reference#feature):
  - **Features** are text files (written in Gherkin, a non-technical understandable language) that define workflows and scenarios (based on user stories)
  - **Steps** implement fine-grained logic in Ruby (models, controllers) or [Capybara](http://www.sitepoint.com/basics-capybara-improving-tests/) (views & interactivity). They follow keywords such as `Given / When / Then`

---

### 1. Cucumber Installation and Setup
- Follow the steps [here](https://cucumber.io/docs/reference/rails)
- Running `git status` should show the following:
![cucumber_install](https://cloud.githubusercontent.com/assets/761959/10716141/0c36909c-7b6a-11e5-8e7f-9d09db1849a0.png)
- Git commit can be viewed online [here](https://github.com/hanmd82/merchant/commit/a119ce439128a5198928e0bf5144b71fb2c1ab99)
- Follow these [steps](https://github.com/drewda/cucumber-sublime-bundle/tree/st3) to enable Cucumber syntax support in Sublime Text 3

### 2. Writing your first Cucumber feature (cuke)
- Create a feature file and add the following lines:

        Feature: Visit store to select and buy items

        Users should be able to view the store inventory and browse items.
        Users can click on store items to add to cart and change quantities.
        Users should be able to check out their cart and make payment.

        Scenario: View an item's details
          Given the user is at the products catalogue page
          When the user clicks on the Oranges link
          Then the user should see the Oranges item details
          And the user should see the back URL
          And the user should be able to go back to the products catalogue page

- run `rake cucumber` to generate the missing steps (code commit available [here](https://github.com/hanmd82/merchant/commit/c95240e35ddec0143147cf72b212b0996917afde))
![cukes1](https://cloud.githubusercontent.com/assets/761959/10716606/36ca583e-7b79-11e5-9b77-6ae0713818ff.png)

- create a `steps` file and add the generated code (code commit available [here](https://github.com/hanmd82/merchant/commit/89c400e7e831f091f5c6a19e4f1d2682e1069e15))
![cukes2](https://cloud.githubusercontent.com/assets/761959/10716670/2b82c7ac-7b7b-11e5-8cbe-e9bdf67edf1e.png)

- add the `steps` details to make the cukes green (code commit available [here](https://github.com/hanmd82/merchant/commit/d76afbb34ea644098ecd42847f720477df421938))
![cukes3](https://cloud.githubusercontent.com/assets/761959/10716822/da70aa8c-7b7f-11e5-97c6-e740df1042b6.png)

---

### Useful links for future reference:

  - [Capybara with Cucumber](https://github.com/jnicklas/capybara#using-capybara-with-cucumber)
  - [Outside-in BDD](http://www.sarahmei.com/blog/2010/05/29/outside-in-bdd/)
  - [Jumpstart Labs - RSpec and BDD](http://tutorials.jumpstartlab.com/topics/internal_testing/rspec_and_bdd.html)