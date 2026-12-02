# GUÍA DE INSTALACIÓN

**Tipo de desarrollo:** Estándar

**Nombre del curso:** **PostgreSQL Intermedio (versión 18)**

## 1. Hardware

- Memoria RAM 16 Gb
- 2 CPUs
- Unidad de disco de 200GB (crecimiento dinámico)

## 2. Software

- VM Linux Ubuntu de preferencia la última versión o superior (24+) de escritorio en modo Grafico.

- Crear una cuenta de usuario:

  1. usuario: `student`
  2. password: `Raiz1234`

- Actualizar el catalogo de Linux Ubuntu

  1. `sudo apt update && sudo apt upgrade -y`

- Ampliar la memoria swap

  1. `su -`
  2. `free -h`
  3. `sudo fallocate -l 16g /swapfile`
  4. `sudo chmod 600 /swapfile`
  5. `sudo mkswap /swapfile`
  6. `sudo swapon /swapfile`
  7. `sudo cp /etc/fstab /etc/fstab.bak`
  8. `echo /swapfile none swap sw 0 0 | sudo tee -a /etc/fstab`

- Instalar PostgreSQL 18 para Linux Ubuntu

  1. `sudo apt update`
  2. `sudo apt install -y postgresql-common`
  3. `sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh`
  4. `sudo apt install curl ca-certificates`
  5. `sudo install -d /usr/share/postgresql-common/pgdg`
  6. `sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc –f ail https://www.postgresql.org/media/keys/ACCC4CF8.asc`
  7. `sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"`
  8. `sudo apt update`
  9. `sudo apt install postgresql-18`
  10. `sudo su – postgres`
  11. `sudo apt update`
  12. `sudo apt install curl`

- Instalar pgAdmin para acceso a la base de datos PostgreSQL

  1. `curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add`
  2. `sudo sh -c 'curl https://www.pgadmin.org/static/packages_pgadmin_org.pub`
  3. `sudo apt-key add && echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(dpkg --status tzdata|grep Provides|cut -f2 -d'-') pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'`
  4. `sudo snap install pgadmin4`
  5. `sudo reboot`
