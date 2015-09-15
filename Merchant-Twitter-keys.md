The following steps detail how to create a new Twitter application, generate your Twitter API keys and connect an external application to use Twitter for user authentication OAuth.

## Setting up on local environment

1. Go to https://apps.twitter.com/ to create a new app - let's call it merchant.![twitter_app_callback](https://cloud.githubusercontent.com/assets/761959/9880295/a7bda41a-5bfd-11e5-8f05-66d995999338.png)


2. Navigate to your newly created Twitter app and copy the API key (you may need to generate the secret token). See twitter_api_keys.png

3. Update local environment variables

    Back in local environment, go to the system .bashrc file

        $ vi ~/.bashrc

    Enter the following:

        export TWITTER_API_KEY=###################
        export TWITTER_API_SECRET=@@@@@@@@@@@@@@@@@@@@@@@@@@@

    Then save and exit

        :wq

4. open a new Terminal window and check that the environment variables are accessible

        $ echo TWITTER_API_KEY
        $ echo TWITTER_API_SECRET

5. Restart the Rails app

        $ rails s

6. Go to product page and sign in. You should be asked to allow permissions for your Twitter account, and after this, you should be redirected back to the products page.

    If you see a 401 Authorization Error, check that you have put in the callback URL to http://127.0.0.1/. This is also mentioned in the [tutorial page](http://tutorials.jumpstartlab.com/projects/merchant.html) under the paragraph 'Trying It Out'

--- 

## Setting up on Heroku

1. Set up Twitter keys in Heroku environment variables:

        $ heroku config:set TWITTER_API_KEY=################### -a $YOUR_APP_NAME
        $ heroku config:set TWITTER_API_SECRET=@@@@@@@@@@@@@@@@@@@@@@@@@@@ -a $YOUR_APP_NAME

2. Navigate to your Heroku page 

        $ heroku open

3. You should be able to log in using your new Twitter keys