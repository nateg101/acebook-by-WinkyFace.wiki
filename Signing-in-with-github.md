We're still attempting to complete this task. We've found ourselves copy and pasting some walkthroughs from various sites, where each offers a slightly different approach in terms of implementation. This has made the task confusing and we're not fully understanding thus far what each of the dependencies is doing.

In Gemfile...
    ``` gem 'omniauth-github', github: 'intridea/omniauth-github'```

In config/routes.rb...
   ```devise_for :users, :controllers => { :omniauth_callbacks => "callbacks" }```

In apps/controllers/callbacks_controller.rb...
   ```class CallbacksController < Devise::OmniauthCallbacksController
        def github
          @user = User.from_omniauth(request.env["omniauth.auth"])
        sign_in_and_redirect @user
        end
      end
```

Terminal command to ammend user table
   ```rails g migration AddColumnsToUsers provider uid
       bundle exec rake db:migrate```

Add omniauthable module and from_omniauth class method to the model
```
class User < ActiveRecord::Base
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable,
         :omniauthable

  def self.from_omniauth(auth)  
    where(provider: auth.provider, uid: auth.uid).first_or_create do |user|
      user.provider = auth.provider
      user.uid = auth.uid
      user.email = auth.info.email
      user.password = Devise.friendly_token[0,20]
      user.save!
    end
  end
end
```

Create Github App

[https://github.com/settings/applications/new](https://github.com/settings/applications/new)

Set site url to http://localhost:3000/posts and callback url to http://localhost:3000/users/auth/github/callback

When we done, go to the config/initializers/devise.rb and add omiauth config 
(paste your client ID and secret instead of placeholders) - **use .env file to keep client_id and password secret.**

```
config.omniauth :github, 'CLIENT_ID', 'APP_SECRET', :scope => 'user:email'
Well done! Restart server and go to "/users/sign_in", you will see link for github sign in.
```



Resources used

[https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)

[https://medium.com/@salmaeng71/devise-authentication-guide-with-github-omniauth-for-rails-application-220aa52d5b82](https://medium.com/@salmaeng71/devise-authentication-guide-with-github-omniauth-for-rails-application-220aa52d5b82)

[https://www.digitalocean.com/community/tutorials/how-to-configure-devise-and-omniauth-for-your-rails-application#step-6-get-the-client-id-and-client-secret-from-the-oauth-service-provider](https://www.digitalocean.com/community/tutorials/how-to-configure-devise-and-omniauth-for-your-rails-application#step-6-get-the-client-id-and-client-secret-from-the-oauth-service-provider)