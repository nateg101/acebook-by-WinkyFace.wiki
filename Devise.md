# Set Up

Documentation on Devise is extensive:

[Devise Github repository](https://github.com/plataformatec/devise)

[Quick setup summary](https://guides.railsgirls.com/devise)

In order to amend html.erb pages created by Devise:

Run $ rails generate devise:views, this copies the devise views to your project.

The sign in view will then be located at app/views/devise/sessions/new.html.erb

More info: [https://github.com/plataformatec/devise#configuring-view](https://github.com/plataformatec/devise#configuring-view)s

# Working with Routes

- Application controller
Our first goal was to block access to any routes if you are not signed in. We did this by implementing the following in Application Controller:

```
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception
  before_action :authenticate_user!

#This method is to override the path after you sign in
  protected
  def after_sign_in_path_for(_resource)
    "/posts"
  end

#This method is to override the path after you sign out
  def after_sign_out_path_for(_resource)
    "/users/sign_in"
  end

end
```

Our next goal was for the root route to display the sign up form. This was challenging because Devise set up the form and the 'user/sign_up' and 'user/sign_in' route, and it will always redirect to the `after_sign_out_path` page if user is not authenticated. However, we wanted it to redirect to the root route.

First we changed `after_sign_out_path` redirect to

```
  def after_sign_out_path_for(_resource)
    "/"
  end
```

Next, we wanted to render the 'sign_up' page to the root. However, we did not have access to root in any controller. So we first edited `routes.rb`:

```
root 'home#index'
```

Then we created a Home Controller to control the root #index:

```
class HomeController < ApplicationController

#this will override the before action in ApplicationController
  skip_before_action :authenticate_user!, :only => [:index]

  def index

  end

end
```

However, when we tried to render the 'sign_up' page in `root#index` it threw up an error that our Sign Up `.erb` view was not recognising the variable/method `resource`. So we added the following to Application Helper:

```
module ApplicationHelper

  def resource_name
    :user
  end

  def resource
    @resource ||= User.new
  end

  def devise_mapping
    @devise_mapping ||= Devise.mappings[:user]
  end
  
end
```
This allowed unauthenticated users to redirect back to '/users/sign_up' when they tried to access '/posts'.
However, the goal was to have unauthenticated users redirect to the index at '/'.

We created a custom Warden (session handler middleware) failure app to control the behaviour of failed authentication that directed to the index.
_/lib/my_failure_app.rb_
```
class MyFailureApp < Devise::FailureApp
  def route(_scope)
    :index
  end
end
```
we then added the new failure app to the warden configuration in '_/config/initializers/devise.rb_'
```
config.warden do |manager|
  manager.failure_app = MyFailureApp
end
```
Finally, we wanted authenticated users to be redirected to their '/posts' page if they tried to access the index. 
We added a condition to the index route in the Home Controller that redirects to /posts if there is a logged in user.
```
def index
  if current_user
    redirect_to :posts
  else
    render 'devise/registrations/new'
  end
end
```
