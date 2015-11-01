## Summary
The following describes the remaining steps towards completion of the `merchant` application

## BDD Scenarios
### Scenario: Submit Purchase
step "Given the user has a pending order" # already done

step "the user is logged in"

  1. create a user with sample data for `provider` and `uid`, refer to data retrieved from Twitter
  2. mock the attributes in `request.env["omniauth.auth"]`: `auth_data["info"]["name"]`, `auth_data["provider"]`, `auth_data["uid"]`, using the steps [here](https://github.com/intridea/omniauth/wiki/Integration-Testing)
  3. navigate to the sessions controller using Capybara, click login and test that the return page is `root_url` with the user's name

step "When the user clicks on Submit Order"

step "Then the order will marked as submitted"

step "And there will be no pending orders"

### Scenario (optional): Reload user's cart upon login
### Scenario (optional): Combine pending carts after login

## Remaining Concepts
- Libraries, Tasks and delayed jobs
- Database Seeding
- Factories for TDD