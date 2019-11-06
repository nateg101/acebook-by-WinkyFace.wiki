# Using Factory Bot To Create A User

* To install the gem follow the instructions in the link - [Thought Bot Github](https://github.com/thoughtbot/factory_bot/blob/master/GETTING_STARTED.md).

* If using rails then add the following to your `rails_helper.rb`.
``` 
RSpec.configure do |config|
  config.include FactoryBot::Syntax::Methods
end
```
* In the spec file created a `factories.rb` file with the below code: 
```
FactoryBot.define do
  factory :user do
    email { 'person@person.com' }
    password { 'password' }
  end
end 
```
* To implement this in the controller spec:

```
  before :each do
    @user = FactoryBot.create(:user)
    sign_in @user
  end
```
