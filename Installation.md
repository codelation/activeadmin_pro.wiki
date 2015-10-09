Active Admin Pro is a private GitHub repository, so there's a little more setup required to fetch the gem when running `bundle install`.

## Development

If you have access to clone this repository, you should have no problem fetching the gem in development using the SSH URL. Add the gem to your Gemfile with the git URL.

```ruby
gem "activeadmin_pro", git: "git@github.com:codelation/activeadmin_pro.git"
```

And install with Bundler.

```bash
bundle install
```

## Production

This is where things get tricky. If you're deploying this to your own box, you just need to make sure that box (or Docker container) has SSH access to the git repository and you're good to go.

### Heroku Instructions

