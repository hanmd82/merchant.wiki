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