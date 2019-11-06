Documentation on Devise is extensive:

[Devise Github repository](https://github.com/plataformatec/devise)

[Quick setup summary](https://guides.railsgirls.com/devise)

In order to amend html.erb pages created by Devise:

Run $ rails generate devise:views, this copies the devise views to your project.

The sign in view will then be located at app/views/devise/sessions/new.html.erb

More info: [https://github.com/plataformatec/devise#configuring-view](https://github.com/plataformatec/devise#configuring-view)s