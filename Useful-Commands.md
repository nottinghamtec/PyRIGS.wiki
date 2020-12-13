Copy live data to staging instance: 

`heroku pg:copy pyrigs::HEROKU_POSTGRESQL_NAVY_URL DATABASE_URL -a pyrigs-staging`

Can't `pip3 install -r requirements.txt` because of missing pg_config?:

`sudo apt install libpg-dev`