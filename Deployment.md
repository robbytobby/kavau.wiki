# Deployment
Das Deployment läuft mittels Capistrano. 

production.rb
    server 'SERVER_URL', user: 'SERVER_USER', roles: %w(web app db), primary: true
    set :user, :SERVER_USER
    set :branch, :production
    set :stage, :production
    set :servername, '(SUB)DOMAIN_NAME'
    set :rails_env, :production
    set :deploy_to, 'SERVER_DIRECTORY'

