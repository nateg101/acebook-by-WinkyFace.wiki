# APIs and JSONs
Here's the `:index` method on the Posts controller:
``` ruby
  def index
    posts = Post.all unless params[:wall_id]
    posts = Post.where(wall_id: params[:wall_id]) if params[:wall_id]

    render json: posts, :include => { 
      :user => { :only => [:id, :username] },
      :get_likes => { :only => [:id] },
      :comments => {
         :only => [:message, :id, :user_id, :created_at, :updated_at],
        :include => { :user => { :only => [:id, :username] },
                      :get_likes => { :only => [:id] }
          } 
      }
    }
  end
```
Rails generally expects to render an HTML.erb file with the same name as the route when a controller method is called, this can be bypassed by forcing it to render JSON instead - as we did here.  
  
We tell Rails to render all our posts (fetched at the start of the method) and include a bunch of info about them - associated user account, list of likes (gross, but we didn't have time to just include a count of likes), as well as all the comments and their associated info.  
  
Each `:symbol` reprensents a method called on each `post` in the `posts` variable. e.g. `post.user`, `post.comments`, `post.get_likes`. The same goes for all the comments and their associated objects.