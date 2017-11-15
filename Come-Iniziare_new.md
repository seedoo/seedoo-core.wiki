Per il funzionamento dell'applicazione è necessario un ambiente GNU/Linux con database PostgreSQL.
La seguente procedura è basata sulla distribuzione GNU/Linux Ubuntu 16.04 amd64.

## Installazione dipendenze di sistema

Installare da utente root i seguenti pacchetti:

```bash
apt-get install wkhtmltopdf node-less inkscape pandoc texlive-fonts-recommended \
    build-essential automake autoconf libtool pkg-config python-dev python-virtualenv \
    python-pip python-setuptools libjpeg-dev libgif-dev libpng12-dev libpq-dev libxml2-dev \
    libxslt1-dev libldap2-dev libssl-dev libfreetype6-dev libwebp-dev libdotconf-dev \
    libsasl2-dev libyaml-dev libtiff5-dev postgresql postgresql-client poppler-utils \
    default-jre xvfb git
```
## Download del codice

Creare una cartella e clonare il repository Seedoo Core

```bash
mkdir -p ~/seedoo
cd ~/seedoo
git clone https://github.com/seedoo/seedoo-core.git 
```
Clonare i repository aggiuntivi necessari per il funzionamento di Seedoo:

```bash
cd ~/seedoo
git clone https://github.com/seedoo/l10n-italy.git
```

Seedoo è un'applicazione basata su Odoo. Occorre quindi clonare il repository relativo alla versione di Odoo sviluppata dalla Community, branch 8.0. Successivamente effettuare il checkout del repository al commit xxxx

```bash
cd ~/seedoo
git clone -b 8.0 https://github.com/oca/ocb.git
cd ocb
git checkout af121950dd8be3bc891e7ae783ce387189164748
```
## Creazione Python virtualenv

Seedoo è scritto in python e richiede una serie di librerie dedicate. Creare un virtualenv python ed installare le dipendenze necessarie:

```bash
cd ~/seedoo
virtualenv venv
./venv/bin/pip install --no-binary :all: -r ocb/requirements.txt 
./venv/bin/pip install --no-binary :all: -r seedoo-core/requirements.txt
```

## Creazione utente database PostgreSQL

Creare un utente PostegreSQL dedicato per Seedoo con i diritti per la creazione di database. 

Collegarsi al database PostgreSQL come utente amministratore (utente *postgres*) è possibile effetture la creazione dell'utente *seedoo* con la seguente query:

```bash
sudo bash
su - postgres
echo "CREATE ROLE seedoo NOSUPERUSER NOCREATEROLE CREATEDB LOGIN INHERIT NOREPLICATION ENCRYPTED PASSWORD 'seedoo';" | psql
exit
exit
```

## Avvio Odoo

Avviare Odoo usando lo script run.sh :

```bash
cd ~/seedoo
bash seedoo-core/run.sh

#!/bin/bash

Xvfb :10 &

export DISPLAY=":10"

./venv/bin/python ./ocb/openerp-server \
    --addons-path=ocb/openerp/addons,ocb/addons,seedoo-core,l10n-italy \
    --xmlrpc-port=8069 \
    --db_host=127.0.0.1 \
    --db_port=5432 \
    --db_user=seedoo \
    --db_password=seedoo \
    --logfile=$HOME/seedoo.log &

```
Una volta avviato Odoo collegarsi via browser al backend tramite l'indirizzo `http://<address>:8069`, dove **address** è l'indirizzo della macchina.

## Creazione Database Odoo

Collegarsi via browser al backend e creare un database di partenza per i moduli Seedoo con i seguenti dati:

* Password principale: `admin`
* Scegli un nome per il database: `seedoo`
* Lingua Predefinita: `Italian/Italiano`
* Scegli una password: `<la_tua_password>` , dove **la_tua_password** è la password che sceglierai per l'utente admin.
* Conferma password: `<la_tua_password>` , dove **la_tua_password** è la password che sceglierai per l'utente admin.

Completata la creazione del database il sistema accederà automaticamente con l'utenza admin appena creata al backend.

## Installazione Moduli Seedoo

Accedere al backend con l'utenza admin e procedere con la ricerca dei moduli Seedoo in Configurazione > Moduli in locale.
Procedere l'istallazione dei moduli core:

* Seedoo Gestione Documentale
* Seedoo Protocollo
* Seedoo Protocollo Dematerializzazione 

Compilare il form di configurazione Seedoo proposto post installazione indicando i dati della propria PA.

In sistema è correttamente installato.

Per accedere:

* Indirizzo:`http://<address>:8069`
* Username: `admin`
* Password: `<la_tua_password>`
