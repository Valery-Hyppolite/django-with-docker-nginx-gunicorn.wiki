# Configure Django with docker, Nginx, and Cerbot for deployment
## If you want to deploy your Django app on an AWS EC2 instance with docker-compose configure with Nginx and Cerbot for SSL, this is for you. 

**Requirements:**
* AWS EC2 running
* Domain or subdomain
* docker installed
* Django project with live db already configured in setting.py

****NOTE****: No db image or container will be created for this deployment.  

**DOCUMENT LAYOUT**
1. * Create a script to run some Python commands
1. * Create a docker file
1. * create an Nginx configuration file and docker file
1. * Create a docker-compose file

**All files should be placed in the root of your project folder. Check the screenshot below as an example.**

![image](https://github.com/Valery-Hyppolite/django-with-docker-nginx-gunicorn/assets/83102811/5b97d037-d26a-43a9-ba8e-2e9734b78532)


## Create a script
In your root folder, create a script with the name: **entrypoint.sh**, place the text below, and save it. This script will run migration, collect your static file, and let Gunicorn start your application. 

![image](https://github.com/Valery-Hyppolite/django-with-docker-nginx-gunicorn/assets/83102811/fe3507be-4eb5-4e43-b437-1c92d40ab7fa)

#!/bin/sh
python manage.py collectstatic --noinput
python manage.py migrate
gunicorn  productInventory.wsgi:application --bin "0.0.0.0:8000"

## Create a docker file
This docker file will create an app directory. In that directory, we'll create an env, copy your requirement.txt file, entrypoint.sh file, and your project.

![image](https://github.com/Valery-Hyppolite/django-with-docker-nginx-gunicorn/assets/83102811/a1ef6ab9-e33f-4721-8ab1-79d3390ce2b1)

you can also create a user for this docker file by uncommenting out the "**useradd**" section. it's not necessary but it is best practice. 


## Create Nginx config file and docker file
* create a folder in the root directory of your project named nginx.
* Inside that folder create a file named: **default.conf** and a docker file named **Dockerfile**
* In the config file, past this text in it. 


![image](https://github.com/Valery-Hyppolite/django-with-docker-nginx-gunicorn/assets/83102811/8ce8e6cd-e172-4490-a888-0d90d230521a)


Set your staticfiles location. Replace the **staticfiles** name with your **STATIC_ROOT** file name which you can find under setting.py 
Leave everything as default.

**CREATE DOCKERFILE FOR NGINX**
* This docker file copy the default.config file to nginx container ect directory and create a directory for your staticfile.


![image](https://github.com/Valery-Hyppolite/django-with-docker-nginx-gunicorn/assets/83102811/8fe0b498-7ff8-4bad-84fb-2134f76e767d)

FROM nginx:alpine3.17-slim
COPY ./default.conf /etc/nginx/conf.d/default.conf
RUN  mkdir -p /app/staticfiles






