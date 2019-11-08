# Forms

## To delete

To delete a post, you would use the following syntax:

```
<%= form_for(post, :html => { :method => :delete }) do |f| %>
    <%= f.submit "Delete Post" %>
<% end %>
```

This is where `post` refers to the object and record.

To delete a comment, which is a child of post, you would replace `post` with `[post, comment]`.

## To edit

First add to your erb:
```
 <%= link_to edit_post_path(post) do %>
    Edit post<br>
 <% end %>
```

Then put this in your edit.html.erb:
```
<%= form_with(model: @post, local: true) do |form| %>
<p>
    <%= form.label :message %><br>
    <%= form.text_area :message %>
  </p>
  <%= form.submit %>
<% end %>
```