Heroku é uma plataforma onde você pode publicar a aplicação. [https://www.heroku.com/](https://www.heroku.com/)
Existe ainda o o PythonAnywhere. [https://www.pythonanywhere.com/](https://www.pythonanywhere.com/)
Em ambos, você pode começar gratuitamente e caso precise de mais espaço ou processamento você pode contratar.

Abaixo o passo-a-passo para publicar no Heroku.

1. Criar repositório (local e fazer o push para o Heroku)
    Download HerokuCLI e install
         https://devcenter.heroku.com/articles/heroku-command-line#download-and-install

    No menu Iniciar, executar como administrador o atalho cmd criado

    efetuar login: heroku login, informar email e senha

    obter este repositorio:
       [https://guides.github.com/introduction/flow/](https://guides.github.com/introduction/flow/)

    1a vez:
       cd seurepositoriolocal\erp
       criar Procfile no root, nome do arquivo sem extensão
             web: gunicorn erp.wsgi --log-file -

       criar Procfile.windows no root, nome do arquivo sem extensão
             web: python manage.py runserver 0.0.0.0:5000

       criar requirements.txt
              dj-database-url==0.4.0
              Django==1.9.2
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

       EXECUTAR:
       heroku create erp4all // criar aplicação
       git init
       heroku git:remote -a erp4all // define o repositorio remoto

       git add . // prepara os arquivos locais, alterados desde o último commit
       git commit -am "Versao Inicial" // faz commit local dos arquivos 
       git push heroku master  // compacta e envia os arquivos para o heroku, 
                               // compila e instala todo o ambiente necessário 
                               // definido em requirements.txt
       heroku run python manage.py collectstatic // se não fez automaticamente

    2a vez em diante:
       cd seurepositoriolocal\erp

       heroku git:remote -a erp4all               
     
       git add . // prepara os arquivos alterados desde o último commit
       git commit -am "seu comentario" // faz commit local dos arquivos 
       git push heroku master  // compacta e envia os arquivos para o heroku, 
                       // compila e instala todo o ambiente necessário 
                               // definido em requirements.txt
                                         
 
       heroku open  // para executar a aplicação

2. criar ambiente virtual local
    executar PowerShell (cmd) como administrador 
    cd repositorios\bitbucket.sapoti\erp
    pip install virtualenv
    virtualenv erpvenv

    erpvenv\Scripts\activate.bat

    (erpvenv) pip install -r requirements.txt
    (erpvenv) pip install dj-database-url
    (erpvenv) pip freeze para salvar o ambiente com tudo instalado
    (erpvenv) heroku local web  -f Procfile.windows // para rodar o servidor na porta configurada (127.0.0.1:5000)

    ao concluir os testes
    (erpvenv) CTRL+BREAK // para parar o servidor
    (erpvenv) erpvenv\Scripts\deactivate.bat

3. Configurar ambiente remoto Heroku
   heroku config:add TZ="America/Sao_Paulo"
   # não fazer ...heroku config:set DISABLE_COLLECTSTATIC=1

   no repositório local: 
   alterar settings.py
       BASE_DIR = os.path.dirname(os.path.dirname(__file__))

       PROJECT_ROOT = os.path.dirname(os.path.abspath(__file__))   
       TIME_ZONE = 'America/Sao_Paulo'   // no lugar de UTC-3, pois USE_TZ=True
       STATIC_ROOT = os.path.join(PROJECT_ROOT, 'staticfiles')

   
       adicionar no topo do arquivo, abaixo de import os
       import dj_database_url  

       adicionar na seção de configuração do banco, após declaração de DATABASES com a base local (não alterar)
       # Update database configuration with $DATABASE_URL. em $DATABASE_URL estão as configurações do Heroku
       db_from_env = dj_database_url.config(conn_max_age=500)
       
       DATABASES['default'].update(db_from_env)

   criar pasta erp/erp/static   com 1 arquivo dentro 
                                     // NÃO FUNCIONOU, sem arquivo, sendo necessario alterar DISABLE_COLLECTSTATIC=1
   se não fez ainda ... fazer: heroku run python manage.py collectstatic  
   // no push faz automatico no Heroku

   alterar templates para:
      {% load static from staticfiles %} em vez de {% load staticfiles %}

   # Simplified static file serving.
   
   # https://warehouse.python.org/project/whitenoise/

   # não fazer STATICFILES_STORAGE = 'whitenoise.django.GzipManifestStaticFilesStorage'




4. Usando o PostgreSQL

    depois de conseguir fazer o deploy dos arquivos da aplicação
    heroku run python manage.py migrate
    heroku run python manage.py createsuperuser

    heroku pg // para ver informações sobre o banco de dados

