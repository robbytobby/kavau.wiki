# Lokale installation

ausgehend von einem frisch installierten Ubuntu 18.04 Desktop

`sudo apt install git postgresql postgresql-server-dev-all gnupg2 curl`

rvm instllieren

`gpg2 --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB`

`\curl -sSL https://get.rvm.io | bash -s stable --rails`

An dieser Stelle bitte die Einstellungen des Gnome-Terminals ändern:
auf "Bearbeiten > Einstellungen > Befehl" den Punkt "Befehl als Login-Shell starten" anwählen. Dann Terminal neu starten.

kavau installieren

`git clone https://github.com/robbytobby/kavau.git`

rvm install "ruby-2.6.1"

cd kavau

gem install bundler

bundle

cp config/database.yml.example config/database.yml

gedit config/database.yml

dort unter default einen usernamen eintragen z.b.
  
  username: kavau

und unter ?production? ein passwort setzen

In der bashrc
export RAILS_ENV...
export RAILS_MASTER_KEY
