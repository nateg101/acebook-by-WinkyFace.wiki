# Users Own Posts
* Add foreign key to Posts table, referencing User ID
- Added associations to Models: Post belongs to User, User has many Posts
- created DB migration
* Create Unit test for Post association
- check that a post knows which user created it
* Unit tested for Post Controller Destroy method
- Had issues where page wouldn't refresh when delete button clicked, ended up being an incorrect implementation of the rails form builder:
``` ruby
<%= form_for(post, :html => { :method => :delete, **:remote => true**}) do |f| %>
<%= f.submit "Delete Post" %>
```
More  info about rails form helpers [here](https://guides.rubyonrails.org/form_helpers.html)
- `:remote => true` stops the refresh, even though the server handles the request. Removing this fixed the issue and the test passed
- Had issues where routes were redirecting during unit tests due to there being no authenticated user, fixed the issue with Rails Devise helper method `sign_in` and [FactoryBot](https://github.com/nateg101/acebook-by-WinkleFace/wiki/Factory-Bot) creation of user object to sign in
- Also had confusion about params syntax, other tests hold all post params in a post key, however delete ID comes from the URL so this is not required for the destroy route:
``` ruby
describe "DELETE/:id" do
  it "deletes a post" do
    post = Post.create(message: "Hello, world!", user_id: @user.id)
    params = { id: post.id }
    delete :destroy, params: params
    expect(Post.all.length).to eq 0
  end
end
```

#### Line Breaks
* Change new post form to text_area  

_posts/new.html.erb_
``` ruby 
<%= form_for @post do |form| %>
  <%= form.label :message %>
  <%= form.text_area :message %>

  <%= form.submit "Submit" %>
<% end %>
```
* Allow line breaks in the html file using rails helper method  
_posts/_post.html.erb_
``` ruby
<%= simple_format post.message %>
```
