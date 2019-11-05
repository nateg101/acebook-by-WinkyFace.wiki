* Create Heroku App
* Connect app to github repo under Deploy settings
* Enable Automatic deploys and 'Wait for CI to pass before deploy'
* run `heroku run rake db:migrate` to create database tables
  - this has been moved to the Procfile to automatically migrate on build
