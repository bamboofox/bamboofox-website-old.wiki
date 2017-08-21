Welcome to the bamboofox-website wiki!

## Compile assets

```bash
rake assets:precompile RAILS_ENV=production
```

## Add user to admin

```bash
rails console -e production
user = User.find(id)
user.add_role :admin
```