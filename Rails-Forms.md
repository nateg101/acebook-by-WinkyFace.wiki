# Forms

To delete a post, you would use the following syntax:

```
<%= form_for(post, :html => { :method => :delete }) do |f| %>
    <%= f.submit "Delete Post" %>
<% end %>
```

This is where `post` refers to the object and record.

To delete a comment, which is a child of post, you would replace `post` with `[post, comment]`.