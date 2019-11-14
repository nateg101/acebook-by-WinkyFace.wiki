# ApplicationController  
Here we add an accessor for the `@current_user` instance variable, allowing the `current_user` method to be used to get the user object after authentication.  
We also add a custom `NotAuthorisedException` that returns an error to the client alerting them to the failed attempt. This is used throughout the API controllers if the user tries to CRUD content that doesn't belong to them.  
Finally we add the `authenticate_user!` method that replaces Devise `before_action` authentication. It creates a Decode command and sets the resultant user object as the `@current_user` instance variable referenced above.
``` ruby
  attr_reader :current_user

  rescue_from NotAuthorisedException, with: -> {
    render json: { error: 'Not Authorised' }, status: :unauthorized
  }

  private_methods

  def authenticate_user!
    @current_user = DecodeAuthenticationCommand.call(request.headers).result
    raise NotAuthorisedException unless @current_user
  end
```
  
# AuthsController  
Nothing special here, return the token in the JSON if successful, the error message if not.
``` ruby
class Api::V1::AuthsController < ApplicationController
  skip_before_action :authenticate_user!

  def create
    puts params
    token_command = AuthenticateUserCommand.call(*auth_params.values)
    ## create an instance of AuthenticateUserCommand 
    ## and pulls out result from attr_accessor
    if token_command.success?
      render json: { success: { token: token_command.result } } 
    else
      render json: { failure: { message: token_command.errors } }, status: :unauthorized
    end
  end


  private

  def auth_params
    params.require(:auth).permit(:email, :password)
  end

end
```
  
# Users Controller  
We use a `begin rescue end` block to catch a failed user creation and send back a message to the client with details. `create!` is used, as the normal `create` method returns the user object if it already exist, where including the bang (`!`) forces the error.  
``` ruby
class Api::V1::UsersController < ApplicationController
  skip_before_action :authenticate_user!, :only => [:create]

  def create
    begin
      User.create!(user_params)
      render json: { success: {} }
    rescue StandardError => e
      render json: { failure: { message: e.message } }, status: 409
    end
  end

  private

  def user_params
    params.require(:user).permit(:email, :password, :username)
  end
end
```