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
      end```


Resources used

[https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)

[https://medium.com/@salmaeng71/devise-authentication-guide-with-github-omniauth-for-rails-application-220aa52d5b82](https://medium.com/@salmaeng71/devise-authentication-guide-with-github-omniauth-for-rails-application-220aa52d5b82)

[https://www.digitalocean.com/community/tutorials/how-to-configure-devise-and-omniauth-for-your-rails-application#step-6-get-the-client-id-and-client-secret-from-the-oauth-service-provider](https://www.digitalocean.com/community/tutorials/how-to-configure-devise-and-omniauth-for-your-rails-application#step-6-get-the-client-id-and-client-secret-from-the-oauth-service-provider)