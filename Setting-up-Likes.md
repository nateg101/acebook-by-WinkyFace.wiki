## Acts As Votable
After some research we found the [acts_as_votable](https://github.com/ryanto/acts_as_votable) gem. 
We installed the gem then followed the instructions [here](https://medium.com/rails-ember-beyond/how-to-build-a-social-network-using-rails-eb31da569233) to set it up (only the Likes section half way down the page). Some further construction came from the Gem github page.
 
#### Setup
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

_config/routes.rb_
``` ruby 
post '/posts/:post_id/like', to: 'likes#upvote', as: 'like_post'
post '/posts/:post_id/unlike', to: 'likes#downvote', as: 'unlike_post'
post '/posts/:post_id/comment/:comment_id/like', to: 'likes#upvote', as: 'like_post_comment'
post '/posts/:post_id/comment/:comment_id/unlike', to: 'likes#downvote', as: 'unlike_post_comment'
```
And created the methods in the Likes controller:  
_note: we used upvote and downvote to avoid conflicts with the `like` constant_
``` ruby 
class LikesController < ApplicationController
  before_action :find_likeable

  def upvote
    @likeable.liked_by current_user
    redirect_to posts_url
  end

  def downvote
    @likeable.disliked_by current_user
    redirect_to posts_url
  end

  private

  def find_likeable
    @likeable_type = params[:likeable_type].camelize
    @likeable = @likeable_type.constantize.find(params[:likeable_id])
  end

end
```

finally we added the like form to the post and comment views:  
_posts/post.html.erb_
``` ruby
 <%= render partial: 'likes/form', locals: { likeable: post } %>

<%= render partial: 'likes/form', locals: { likeable: comment } %>
```
  
_likes/form.hrml.erb_
``` ruby
<% if current_user.liked? likeable %>
  <%= form_tag unlike_post_path(likeable_type: likeable.class.to_s, likeable_id: likeable.id, post_id: likeable.id), method: :post do %>
    <% button_tag class: 'btn btn-block liked' do %>
      <%= fa_icon 'thumbs-down' %> unlike

    <% end %>
  <% end %>
  <%= likeable.get_likes.size %>
<% else %>
  <%= form_tag like_post_path(likeable_type: likeable.class.to_s, likeable_id: likeable.id, post_id: likeable.id), method: :post do %>

    <% button_tag class: 'btn btn-block liked' do %>
      <%= fa_icon 'thumbs-up' %> like

    <% end %>
  <% end %>
  <%= likeable.get_likes.size %>
<% end %>
```