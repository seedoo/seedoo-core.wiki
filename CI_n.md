Per il funzionamento dell'applicazione è necessario un ambiente GNU/Linux con database PostgreSQL.
La seguente procedura è basata sulla distribuzione GNU/Linux Ubuntu 16.04 amd64.

## Installazione dipendenze di sistema

Installare i seguenti pacchetti:

```bash
sudo apt-get install wkhtmltopdf node-less inkscape pandoc texlive-fonts-recommended \
    build-essential automake autoconf libtool pkg-config python-dev python-virtualenv \
    python-pip python-setuptools libjpeg-dev libgif-dev libpng12-dev libpq-dev libxml2-dev \
    libxslt1-dev libldap2-dev libssl-dev libfreetype6-dev libwebp-dev libdotconf-dev \
    libsasl2-dev libyaml-dev libtiff5-dev postgresql postgresql-client poppler-utils \
    default-jre xvfb git
```
## Download del codice

Creare una cartella e clonare il repository [seedoo-core](https://github.com/seedoo/seedoo-core)

```bash
mkdir -p ~/seedoo
cd ~/seedoo
git clone https://github.com/seedoo/seedoo-core.git 
```

Clonare il repository [l10n-italy](https://github.com/seedoo/l10n-italy) necessario per il funzionamento della Posta Elettronica Certificata (PEC) in Seedoo:

```bash
cd ~/seedoo
git clone -b 8.0 https://github.com/seedoo/l10n-italy.git
```
Clonare il repository [server-tools](https://github.com/flosslab/server-tools) necessario per la gestione della Posta Elettronica Ordinaria (PEO) in Seedoo:

```bash
cd ~/seedoo
git clone -b 8.0 https://github.com/flosslab/server-tools.git
```

Seedoo è un'applicazione basata sul framework [Odoo](https://www.odoo.com/it_IT/) 8.0 (Edizione Community).
Occorre quindi clonare il repository [Odoo Community Backports](https://github.com/oca/ocb) (branch 8.0) della [Odoo Community Association](https://odoo-community.org/). Successivamente effettuare il checkout del repository al commit di riferimento.

```bash
cd ~/seedoo
git clone -b 8.0 https://github.com/oca/ocb.git
cd ocb
git checkout 23f3894f5aa98a062a3361f740e994247b9886d1
```

Clonare il repository [web](https://github.com/oca/web.git) contenente alcune moduli e utility indispensabili per il funzionamento di Seedoo ed effettuare il checkout al commit corretto.

```bash
cd ~/seedoo
git clone -b 8.0 https://github.com/oca/web.git
cd web
git checkout 75538033a477a7be04a8c1c068530b025d52dbf7
```

## Creazione Python virtualenv

Seedoo è scritto in python e richiede una serie di librerie dedicate. Creare un virtualenv python ed installare le dipendenze necessarie:

```bash
cd ~/seedoo
virtualenv venv
./venv/bin/pip install --no-binary :all: -r ocb/requirements.txt 
./venv/bin/pip install --no-binary :all: -r seedoo-core/requirements.txt
```

## Creazione cartella dati

Creare la cartella per il salvataggio dei dati

```bash
mkdir ~/seedoo/data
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
```

Una volta avviato Odoo collegarsi via browser al backend tramite l'indirizzo `http://<address>:8069`, dove **address** è l'indirizzo della macchina.

## Creazione Database Odoo

Collegarsi via browser al backend e creare un database di partenza per i moduli Seedoo con i seguenti dati:

- Password principale: `admin`
- Scegli un nome per il database: `seedoo`
- Lasciare disabilitata la casella relativa ai dati demo
- Lingua Predefinita: `Italian/Italiano`
- Scegli una password: `<la_tua_password>` , dove **la_tua_password** è la password che sceglierai per l'utente admin.
- Conferma password: `<la_tua_password>` , dove **la_tua_password** è la password che sceglierai per l'utente admin.

Completata la creazione del database il sistema accederà automaticamente con l'utenza admin appena creata al backend.

## Installazione Moduli Seedoo

Accedere al backend con l'utenza admin e procedere con la ricerca dei moduli Seedoo in Configurazione > Moduli in locale.
Procedere l'istallazione dei moduli core nel seguente ordine:

- Seedoo Gestione Documentale
- Seedoo Protocollo
- Seedoo Protocollo Dematerializzazione 

Cliccare "Salva" nel modulo di configurazione delle cartelle e compilare il form di configurazione Seedoo proposto post installazione indicando i dati della propria organizzazione.

## Configurazione percorso salvataggio dati

Configurare il percorso di salvataggio dei file generati. Andare in **Configurazione** > **Utenti** -> **Utenti**, cliccare su `Administrator` e poi sul pulsante **Modifica**. Nella sezione **Usabilità** abilitare **Funzionalità tecniche** e ciccare su **Salva**.
Effettuare il logout e rientrare con le credenziali precedentemente inserite.
Andare in **Configurazione** -> **Funzioni Tecniche** -> **Parametri** -> **Parametri di sistema**. Cliccare nella voce `ir_attachment.location`, sul pulsante **Modifica** ed inserire nel campo **Valore** il percorso di salvataggio dei dati, preceduto da `file://`.
Per esempio, supponendo che l'utente di sistema si chiami `mario`, inserire il percorso `file:///home/mario/seedoo/data` (cartella creta in precedenza) prestando attenzione al **triplo slash** all'inizio.
Al termine cliccare su **Salva**.

In sistema è correttamente installato.

Per accedere:

- Indirizzo:`http://<address>:8069`
- Username: `admin`
- Password: `<la_tua_password>`
