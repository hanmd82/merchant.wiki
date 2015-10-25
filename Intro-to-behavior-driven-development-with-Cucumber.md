## Key concepts:
- Cucumber is a test framework for behavior-driven development (BDD). It consists of features and steps:
  - **Features** are text files that define workflows and scenarios (based on user stories): `Given / When / Then`
  - **Steps** are Ruby files that implement fine-grained logic in Ruby (models, controllers) or [Capybara](http://www.sitepoint.com/basics-capybara-improving-tests/) (views & interactivity)
- Cucumber is written in Gherkin - a domain-specific language (DSL)

---

### 1. Cucumber Installation and Setup
- Follow the steps [here](https://cucumber.io/docs/reference/rails)
- Running `git status` should show the following:
![cucumber_install](https://cloud.githubusercontent.com/assets/761959/10716141/0c36909c-7b6a-11e5-8e7f-9d09db1849a0.png)