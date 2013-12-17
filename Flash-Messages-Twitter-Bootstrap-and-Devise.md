This tutorial was made using Rails 4 and Devise 3 and Bootstrap 3

This tutorial is made to show you how to integrate devise flash messages with twitter bootstrap. I wanted to show a way to make devise flash messages look the same as the rest of the site. This will handle normal flash messages and devise flash messages.

<h3>Flash Messages For the Site</h3>

First we will make a rendered view to make the code concise. Within **"app/views/layouts/application.html.erb"** I added `<%= render 'layouts/messages' %>`.

My file looks like:

    <body>
      <%= render 'layouts/header' %>
      <div class="container">
        <%= render 'layouts/messages' %>
        <%= yield %>
        <%= render 'layouts/footer' %>
      </div>
    </body>

Next we have to make the messages file. Make a new file in **"app/views/layouts/_messages.html.erb"** and add:

    <% flash.each do |key, value| %>
      <div class="alert alert-<%= key %>">
        <a href="#" data-dismiss="alert" class="close">×</a>
          <ul>
            <li>
              <%= value %>
            </li>
          </ul>
      </div>
    <% end %>

This will give us flash messages for the entire site.

<h3>Flash Messages For Devise</h3>

For devise you need to override the way devise handles flash messages. Create a file called devise_helper in **"app/helpers/devise_helper.rb"**.

Inside the file you have to create a method called devise_error_messages!, which is the name of the file that tells devise how to handle flash messages. 