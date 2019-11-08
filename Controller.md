# Working with Rails controllers (Action Controller)

### Command line: rails generate controller NAME

## Understand the relationship between resources and REST.

In the config/routes.rb file, you can use the 'resources' method followed by the model name (i.e. resources :posts) will create all possible REST routes for this model. Check your routes with the `rails routes` in command line.

```
Prefix Verb   URI Pattern               Controller#Action
    posts GET    /posts(.:format)          posts#index
          POST   /posts(.:format)          posts#create
 new_post GET    /posts/new(.:format)      posts#new
edit_post GET    /posts/:id/edit(.:format) posts#edit
     post GET    /posts/:id(.:format)      posts#show
          PATCH  /posts/:id(.:format)      posts#update
          PUT    /posts/:id(.:format)      posts#update
          DELETE /posts/:id(.:format)      posts#destroy
```

You will then have methods within your controller file (app > controller > posts_controller.rb) for each route you want to display e.g.

```
class PostsController < ApplicationController
  def new
    @post = Post.new
  end

  def create
    @post = Post.create(post_params)
    redirect_to posts_url
  end

  def index
    @posts = Post.all
  end

  private

  def post_params
    params.require(:post).permit(:message)
  end
end
```

Have a look at our [Devise#Working with routes](https://github.com/nateg101/acebook-by-WinkleFace/wiki/Devise) section for more information when working with Devise.

## Understand nested routing and how to restrict resources routes using except and only.

You can restrict which resource routes to create with except and only e.g.

// only creates index
`resources :posts, only: [:index] `

//creates all except index
`resources :posts, except: [:index]` 

## PARAMS

```
  def comment_params
    new_params = params.require(:comment).permit(:message)
    new_params.merge(user_id: current_user.id, post_id: params[:post_id])
  end
```

The params in a controller looks like a Hash, but it's actually an instance of ActionController::Parameters, which provides several methods such as require and permit.

The require method ensures that a specific parameter is present, and if it's not provided, the require method throws an error. It returns an instance of ActionController::Parameters for the key passed into require.

The permit method returns a copy of the parameters object, returning only the permitted keys and values. When creating a new ActiveRecord model, only the permitted attributes are passed into the model.

# Controller Tests
We used the Posts Controller Spec that was preloaded in the project to create tests to Delete and Update posts. The key here has been to set a `params` variable with the correct argument and to pass it to the `delete` or `patch` argument. For example, to edit a post:

```
params = { :post => {message: "Bye"}, id: post.id }
patch :update, params: params
```
*Note that it was challenging to find what the params should be. We were able to work it out by `puts`ing params in the Controller and looking to see what the http requests displayed*

And to delete a post:
```
params = { id: post.id }
delete :destroy, params: params
```

With an added complexity of a 'child' controller i.e. comments, the params will need to include both the post id and comment id.

_* Describe the Rails routing process from browser request through to controller action._


_* Understand how to respond to requests for different formats (e.g. HTML/ JSON) on the same route._
_* Describe controller filters and how these relate to controller inheritance._