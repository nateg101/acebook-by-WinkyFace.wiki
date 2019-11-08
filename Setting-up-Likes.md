## Acts As Votable
After some research we found the [acts_as_votable](https://github.com/ryanto/acts_as_votable) gem. 
We installed the gem then followed the instructions [here](https://medium.com/rails-ember-beyond/how-to-build-a-social-network-using-rails-eb31da569233) to set it up (only the Likes section half way down the page). Some further construction came from the Gem github page.
 
### Setup
Add the gem to the Gemfile
``` ruby
gem 'acts_as_votable'
```
run `bundle install`then
```
rails generate acts_as_votable:migration
rails db:migrate
```
#### Database
This creates a `votes` database to hold likes for comments and posts. 
![Imgur](https://i.imgur.com/FV4WtfK.png)
The `votable_type` field allows us to store which objet the like is for - either post or comment.

On creation of the like entry in the databse the `vote_flag` is set to TRUE. When unliked, this flag is set to FALSE rather than deleting the entire entry.

![Post liked](https://i.imgur.com/XgNxtXz.png)
![Post Unliked](https://i.imgur.com/j931T3i.png)

#### Rails
We added routes for liking both comments and posts
``` ruby 
_config/routes.rb_
post '/posts/:post_id/like', to: 'likes#upvote', as: 'like_post'
post '/posts/:post_id/unlike', to: 'likes#downvote', as: 'unlike_post'
post '/posts/:post_id/comment/:comment_id/like', to: 'likes#upvote', as: 'like_post_comment'
post '/posts/:post_id/comment/:comment_id/unlike', to: 'likes#downvote', as: 'unlike_post_comment'
```