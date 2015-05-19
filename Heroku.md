To deploy on [Heroku](http://www.heroku.com/):

1. Create a Heroku account
2. Install the [Heroku Toolbelt](https://toolbelt.heroku.com), which is a CLI interface to Heroku
3. On the command line, `heroku login` to log into your Heroku account
4. Prepare the app; to get the source in Github:  
   `git clone https://github.com/cliss/camel.git; cd camel`
5. Create an app within Heroku:  
   `heroku create`
6. Create a [Procfile](https://devcenter.heroku.com/articles/procfile), which tells Heroku how to run your app. Create a new file called `Procfile` with this line as its contents:   
   `web node camel.js`
7. Push the code to Heroku:  
   `git push heroku master`
8. Ensure that there is at least one [dyno](https://devcenter.heroku.com/articles/dynos) to serve Camel:  
   `heroku ps:scale web=1`

Your app should now be deployed and running.

For a more in-depth walkthrough, a slightly dated but more detailed version of the above can be found [on Casey's website](http://www.caseyliss.com/2014/5/1/heroku-first-impressions).