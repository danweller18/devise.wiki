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