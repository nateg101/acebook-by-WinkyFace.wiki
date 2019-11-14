# Remove Devise
1. Remove gems from Gemfile
``` ruby
gem 'devise'
gem 'devise-token_authenticatable', '~> 1.1.0'
gem 'omniauth', '~> 1.9.0'
gem 'omniauth-github', github: 'intridea/omniauth-github'
```
2. Remove Devise actions from ApplicationController
``` ruby
```