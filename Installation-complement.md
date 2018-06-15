http://mapit.poplus.org/docs/self-hosted/

Postgres 9.6 (5433) ya instalado, junto con 9.5(5432)...

sudo apt-get install postgis

Create pgd user

		sudo su - postgres
		createuser -d -E -i -l -P -r -s data_mapit

	Enable postgis extention on postgres
		psql

		CREATE EXTENSION postgis;
		CREATE EXTENSION postgis_topology;
		CREATE EXTENSION fuzzystrmatch;
		CREATE EXTENSION postgis_tiger_geocoder;


apt-get install python-setuptools python-pip
Install python and django
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-install-django-cms-on-a-debian-7-or-ubuntu-13-vps

	apt-get install libpq-dev python-dev libjpeg-dev libpng-dev


Install GeoDjango
https://docs.djangoproject.com/en/dev/ref/contrib/gis/install/#ubuntudebian

	sudo apt-get install binutils libproj-dev gdal-bin
	

2) Install mapIt from git

	sudo apt-get install memcached python-memcache
	git clone --recursive git://github.com/mysociety/mapit.git
	cd mapit
	cp conf/general.yml-example conf/general.yml
	vi conf/general.yml
		(edit db host, user and password)
		IMPORTANT: Comment AREA_SRID, incredibly is uncommented!
	python setup.py install
	pip install virtualenv
	virtualenv .venv
	source .venv/bin/activate
	pip install -e .
	apt-get install python-lxml
	apt-get install python-dev libxml2 libxml2-dev libxslt-dev
	pip install --upgrade lxml
theme folder is empty
	bin/mapit_make_css
	python manage.py collectstatic
	


psql -p 5433
create database mapit;
python manage.py migrate		###Create the database schema

sudo apt-get install libapache2-mod-wsgi

Create generation in admin

python manage.py mapit_import --country_code UY --generation_id 10 --area_type_code CIU --parent_area 143 --name_type_code gadm --commit ./
python manage.py mapit_import --country_code UY --generation_id 10 --area_type_code BAR --parent_area 255 --name_type_code gadm --commit ./

python manage.py mapit_import --country_code UY --generation_id 10 --area_type_code CIU --parent_area 143 --name_type_code gadm --commit ./
python manage.py mapit_import --country_code UY --generation_id 10 --area_type_code BAR --parent_area 289 --name_field  BARRIO --name_type_code gadm --commit ./
python manage.py mapit_import --country_code UY --generation_id 10 --area_type_code MUN --parent_area 289 --name_type_code gadm --commit ./

http://mapit.pormibarrio.uy/area/255/children
http://mapit.pormibarrio.uy/area/289/children