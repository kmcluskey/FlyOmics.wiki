## Populate local DB and run server
1. If the structure of the DB has changed and you need to reinstall it remove everything in the migrations folder apart from _init_.py
2. Reinitialise a new DB
    * > mv db.sqlite3 db.sqlite3.temp
    * > pipenv shell 
    * > python manage.py makemigrations (only if the DB structure has changed)
    * > python manage.py migrate
    * > python manage.py initialisedb data/tissues_life_stages_combine_whole.csv data/1160_peak_cmpd_export.json data/1160_peak_int_export.json 
    * > python manage.py collectstatic
    * > python manage.py runserver
    * > npm run dev

## Populate DigitalOcean and run server

1. Log on to the Server as root
   * > ssh root@178.128.34.72
   * > cd /home/django/djano_project/
   * > git pull 
   * Follow steps above until collectstatic command
   * > npm run build
   * > stop systemctl gunicorn.service
   * > restart systemctl gunicorn.service

2. Transferring files to Digital Ocean 
   * > cd into directory that contains the files you want to transfer
   * > sftp root@178.128.34.72
   * > cd into data directory on Server (under django_projects)
   * > mput files (e.g. tissues_life_stages_combine_whole.csv)

2. Troubleshooting django/ngnix/gunicorn
   * To check the gunicorn logs - including django logging
   * > journalctl -u gunicorn --since today -f
   * To increase the timeout on the nginx - modify: 
   * > nano ./nginx/nginx.conf and/or /etc/gunicorn.d/gunicorn.py





   






