Depois de clonar este repositório para seu computador, faça o seguinte:

       criar Procfile no root, nome do arquivo sem extensão
             web: gunicorn erp.wsgi --log-file -

       criar Procfile.windows no root, nome do arquivo sem extensão
             web: python manage.py runserver 0.0.0.0:5000

       criar requirements.txt
             dj-database-url==0.4.0
             Django==1.10
             gunicorn==19.4.5
             psycopg2==2.6.1
             whitenoise==2.0.61
             requests==2.9.1

       criar arquivo .gitignore no root
             erpvenv
             *.pyc
             staticfiles
             .env
             db.sqlite3

       criar runtime.txt no root  
              python-3.5.1
