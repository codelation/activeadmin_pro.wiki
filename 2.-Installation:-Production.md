This is where things get tricky. If you're deploying this to your own box, you just need to make sure that box (or Docker container) has SSH access to the git repository and you're good to go.

## Heroku Instructions

Active Admin Pro is a private GitHub repository, so there's a little more setup required to fetch the gem when running `bundle install`.