# Deployment
Das Deployment läuft mittels Capistrano. 

## Auf dem Server:

    useradd -m -d 'SERVER_DIR' -s /bin/bash SERVER_USER

z.B. 

    useradd -m -d /var/www/kavau -s /bin/bash kavau

danach den eigenen ssh public key auf dem Server beim SERVER_USER hinterlegen (unter ~/.ssh/authorized_keys, Zugriffsrechte für .ssh 700, für authorized_keys 600

Datenbankuser und Datenbank anlegen (postgresql)

    createuser DB_USER
kein Superuser, Keine Rechte zum Anlegen von Datenbanken oder Usern

    createdb -O DB_USER DB_USER

psql_password für den DB_USER setzten, Extension hstore aktivieren

    psql kavau
    \password DB_USER
    CREATE EXTENSION hstore;

als SERVER_USER rvm installieren:

    gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    \curl -sSL https://get.rvm.io | bash -s stable
    rvm install ruby-2.2.3
    
    # An dieser Stelle ist vermutlich folgendes nötig
    source .profile

    rvm use ruby-2.2.3@global
    gem install bundler

die nötigen Umgebungs-variablen setzen (z.B. in .bashrc - for der Abfrage ob es eine interaktive shell ist)
    export TOKEN_KEY="very long base64 random key for encryption" #save the key very securely
    export HOST="URL"

und eine passende Apache / nginx ... config anlegen für die Domain.
    
das deployment file anpassen (production.rb)

    server 'SERVER_URL', user: 'SERVER_USER', roles: %w(web app db), primary: true
    set :user, :SERVER_USER
    set :branch, :production
    set :stage, :production
    set :servername, '(SUB)DOMAIN_NAME'
    set :rails_env, :production
    set :deploy_to, 'SERVER_DIRECTORY'

danach auf dem localen Rechner:

    cap production deploy:check:directories
legt die benötigten Verzeichnisse an.

dann auf dem Server im Verzeichins SERVER_DIR/shared/config folgende Dateien anlegen:

database.yml

    production:
      adapter: postgresql
      username: DB_USER
      pool: 5
      timeout: 5000
      host: localhost
      database: DB_NAME
      password: DB_PASSWORD

settings.yml

    interest_method_url: 'URL to description of interest calculation method'
    mailer_sender: 'mail_sender@example.org'
    smtp_settings: 
      address: MAIL_SERVER_URL
      port: 25
      authentication: plain
      enable_starttls_auto: true
      user_name: SMTP_USER_NAME
      password: SMTP_USER_PASSWORD
    exception_mailer:
      email: 
        email_prefix: '[PREFIX] '
        sender_address: 'EXCEPTOION_SENDER@example.org'
        exception_recipients: 
          - 'RECIPIENT_ADDRESS_1'
          - 'RECIPIENT_ADDRESS_2'

secrets.yml

    production:
      secret_key_base: A_VERY_LONG_RANDOM_GENERATED_SECRET_KEY

Auf dem Server folgende files hochladen / anlegen
    
    SERVER_DIR/shared/app/assets/images/logo.png #das logo für Briefkopf
    SERVER_DIR/shared/app/assets/images/stempel.png #das Wasserzeichen für das Briefpapier

ein

    cap production deploy:check
auf dem lokalen Rechner sollte jetzt ohne Fehler durchlaufen

mit 

    cap production deploy
den Rest tun. Dabei von Fehler zu Fehler hangeln. Hier war nötig (auf dem Server)





danach lief alles durch. Bleibt noch, einen initialen Admin anzulegen. Dafür als SERVER_USER auf dem server einloggen. 

    cd current
    RAILS_ENV=production bundle exec rails console
    u = User.new(login: 'LOGIN', first_name: 'VORNAME', name: 'NACHNAME', phone: 'TELEFON-NR', role: 'admin', email: 'EMAIL', password: 'PASSWORT', password_confirmation: 'PASSWORT')
    u.save

wenn das User anlegen funktioniert erhälst du als Rückgabe auf den Befehl

    => true

schlägt es aber fehl (false als Rückgabe) dann schau dir die Fehlermeldungen an mittels:
     
    u.errors.messages  
um fehlerhafte Attribute zu korrigieren funktioniert die Syntax:

    u.ATTRIBUT='Neuer Wert'
also z.B.

    u.email = 'foo@bar.org'
speichern mit 
    
    u.save

Danach solltest du dich einloggen können und alles weitere über das Web-Interface erledigen können.
