This tutorial will show you show to allow users and admin to edit their account without providing a password. This will also allow you to update one parameter at a time. 

This tutorial is made using Rails 4 and Devise 3.

<h3>Update User Account Without Password</h3>

First you should override Devise's registrations controller. This file should be **"app/controllers/registrations_controller.rb"**

Next we will add the content to the registrations_controller. NOTE** Make sure that the first line looks like it does below: 

    class RegistrationsController < Devise::RegistrationsController
      def update
        new_params = params.require(:user).permit(:email, :username, :current_password, :password, :password_confirmation)
        change_password = true
        if params[:user][:password].blank?
          params[:user].delete("password")
          params[:user].delete("password_confirmation")
          new_params = params.require(:user).permit(:email, :username)
          change_password = false
        end

        @user = User.find(current_user.id)
        is_valid = false

        if change_password
          is_valid = @user.update_with_password(new_params)
        else
          is_valid = @user.update_without_password(new_params)
        end

        if is_valid
          set_flash_message :notice, :updated
          sign_in @user, :bypass => true
          redirect_to after_update_path_for(@user)
        else
          render "edit"
        end
      end

Next you will need to route registrations to the new controller we just created. **"config/routes.rb"**

    devise_for :users, :controllers => { :registrations => "registrations" }

<h3>Update Admin Account Without Password</h3>

For this part you will add similar code but replace everytime it says 'user' with 'admin'. This will show the full code including the part for the user model. Be sure to notice I added `if params[:user].present?` at the beginning of the code.

In the **"app/controllers/registrations_controller.rb"** file, it will look like this:

    class RegistrationsController < Devise::RegistrationsController
      def update
        if params[:user].present?
          new_params = params.require(:user).permit(:email, :username, :current_password, :password, :password_confirmation)
          change_password = true
          if params[:user][:password].blank?
            params[:user].delete("password")
            params[:user].delete("password_confirmation")
            new_params = params.require(:user).permit(:email, :username)
            change_password = false
          end

          @user = User.find(current_user.id)
          is_valid = false

          if change_password
            is_valid = @user.update_with_password(new_params)
          else
            is_valid = @user.update_without_password(new_params)
          end

          if is_valid
            set_flash_message :notice, :updated
            sign_in @user, :bypass => true
            redirect_to after_update_path_for(@user)
          else
            render "edit"
          end
        end

        if params[:admin].present?
          new_params = params.require(:admin).permit(:email, :username, :current_password, :password, :password_confirmation)
          change_password = true
          if params[:admin][:password].blank?
            params[:admin].delete("password")
            params[:admin].delete("password_confirmation")
            new_params = params.require(:admin).permit(:email, :username)
            change_password = false
          end

          @admin = Admin.find(current_admin.id)
          is_valid = false

          if change_password
            is_valid = @admin.update_with_password(new_params)
          else
            is_valid = @admin.update_without_password(new_params)
          end

          if is_valid
            set_flash_message :notice, :updated
            sign_in @admin, :bypass => true
            redirect_to after_update_path_for(@admin)
          else
            render "edit"
          end
        end
      end
    end

Next you will need to route registrations to the registrations controller just like we did before. **"config/routes.rb"**

    devise_for :admins, :controllers => { :registrations => "registrations" }

I used this page as a guide to help write this: [How To: Allow users to edit their account without providing a password](https://github.com/plataformatec/devise/wiki/How-To:-Allow-users-to-edit-their-account-without-providing-a-password)

I also used chapter two of this book to help: [Learning Devise for Rails](http://www.packtpub.com/learning-devise-for-rails/book)

Next I would recommend looking at <a href= "https://github.com/ravensfan55222/devise/wiki/Flash-Messages-Twitter-Bootstrap-and-Devise">Flash Messages Twitter Bootstrap and Devise</a>