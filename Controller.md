# Working with Rails controllers (Action Controller)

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

_* Describe the Rails routing process from browser request through to controller action._
_* Understand how to respond to requests for different formats (e.g. HTML/ JSON) on the same route._
_* Describe controller filters and how these relate to controller inheritance._