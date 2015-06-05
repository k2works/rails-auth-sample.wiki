### deviseインストール

```
$ rails generate devise:install
```

### devise用モデルインストール

```
$ rails generate devise User
```

### deviseのメーラーオプション設定

_config/environments/development.rb_
```
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```

### マイグレーションの実行

```
$ rake db:migrate
```

### ログイン画面の確認

`rails s`実行後にブラウザで_http://localhost:3000/users/sign_in_にアクセスしてログイン画面を確認する

### deviseモデルのカスタマイズ

```
$ rails generate migration AddUsernameToUsers username:string
$ rake db:migrate
```

### ストロングパラメータ対応

_app/controllers/application_controller.rb_
```ruby
class ApplicationController < ActionController::Base
  before_action :configure_permitted_parameters, if: :devise_controller?

  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.for(:sign_up) << :username
  end
end
```

### deviseビューのカスタマイズ

```
$ rails generate devise:views users
```

### deviseコントローラーのカスタマイズ

```
$ rails generate devise:controllers users
```

_config/routes.rb_

```ruby
devise_for :users, controllers: { sessions: "users/sessions" }
```

カスタマイズしたビューが適用されているか確認する

```
$ rake routes
                  Prefix Verb   URI Pattern                    Controller#Action
        new_user_session GET    /users/sign_in(.:format)       users/sessions#new
            user_session POST   /users/sign_in(.:format)       users/sessions#create
    destroy_user_session DELETE /users/sign_out(.:format)      users/sessions#destroy
           user_password POST   /users/password(.:format)      devise/passwords#create
       new_user_password GET    /users/password/new(.:format)  devise/passwords#new
      edit_user_password GET    /users/password/edit(.:format) devise/passwords#edit
                         PATCH  /users/password(.:format)      devise/passwords#update
                         PUT    /users/password(.:format)      devise/passwords#update
cancel_user_registration GET    /users/cancel(.:format)        devise/registrations#cancel
       user_registration POST   /users(.:format)               devise/registrations#create
   new_user_registration GET    /users/sign_up(.:format)       devise/registrations#new
  edit_user_registration GET    /users/edit(.:format)          devise/registrations#edit
                         PATCH  /users(.:format)               devise/registrations#update
                         PUT    /users(.:format)               devise/registrations#update
                         DELETE /users(.:format)               devise/registrations#destroy
```

### deviseルーターのカスタマイズ

_config/routes.rb_

```ruby
devise_for :users, controllers: { sessions: "users/sessions" },
                   path: "auth",
                   path_names: { sign_in: 'login', sign_out: 'logout', password: 'secret', confirmation: 'verification', unlock: 'unblock', registration: 'register', sign_up: 'cmon_let_me_in' }
```
実行後にブラウザで_http://localhost:3000/auth/login_にアクセスしてログイン画面を確認する

### ログイン画面の編集

_app/views/users/sessions/new.html.erb_ にusername項目を追加する

### I18n対応

_Gemfile_

```ruby
gem 'devise-i18n'
gem 'devise-i18n-views'
gem 'i18n_generators'
```

_config/application.rb_

```ruby
config.i18n.default_locale = :ja
```

モデルの翻訳ファイルを生成する

```
$ rails g i18n_translation ja
```

生成された_config/locales/translation_ja.yml_を編集する
