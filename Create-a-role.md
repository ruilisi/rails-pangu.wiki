### Create a role

运行下面的命令生成创建对应model的migrate

```ruby
$ rails generate devise MODEL
```

然后运行 `rails db:migrate`生成对应的table

运行下面的命令生成创建对应model的controller，并且程序会在route.rb中添加`devise_for :models`，默认情况下rails-pangu会把所有的该scope下的自动生成controller route 加到route path中

```ruby
$ rails generate devise:controllers [scope]
```

你也可以像下面的格式，向其中只添加你需要用到的controller

```ruby
devise_for :models, controllers: { sessions: 'models/sessions' }
```

To set up a controller with user authentication, just add this before_action (assuming your devise model is 'User'):

```
before_action :authenticate_user!
```

For Rails 5, note that `protect_from_forgery` is no longer prepended to the `before_action` chain, so if you have set `authenticate_user` before `protect_from_forgery`, your request will result in "Can't verify CSRF token authenticity." To resolve this, either change the order in which you call them, or use `protect_from_forgery prepend: true`.

If your devise model is something other than User, replace "_user" with "_yourmodel". The same logic applies to the instructions below.

To verify if a user is signed in, use the following helper:

```
user_signed_in?
```

For the current signed-in user, this helper is available:

```
current_user
```

### 