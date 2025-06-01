# 1. Instalar MongoDB
### Importar la clave pública del repositorio oficial de MongoDB
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -

### Añadir el repositorio de MongoDB
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list

### Actualizar la lista de paquetes
sudo apt update

### Instalar MongoDB
sudo apt install -y mongodb-org

![Captura desde 2025-05-31 16-25-06](https://github.com/user-attachments/assets/389bd68f-32da-4504-a3ed-d5b81ed92e07)
![Captura desde 2025-05-31 16-25-17](https://github.com/user-attachments/assets/3fbd355b-cdb8-4381-bff8-b2c8052bbd2f)

### Iniciar el servicio MongoDB
sudo systemctl start mongod

### Verificar que MongoDB está corriendo:
sudo systemctl status mongod
#
![Captura desde 2025-05-31 19-03-45](https://github.com/user-attachments/assets/506ed218-7b2b-4efd-a725-c53b51a1c898)



#Citas

(S/f). Swhosting.com. Recuperado el 1 de junio de 2025, de https://www.swhosting.com/es/comunidad/manual/como-instalar-mongodb-en-tu-servidor-linux

Install MongoDB community edition on Ubuntu. (s/f). Mongodb.com. Recuperado el 1 de junio de 2025, de https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/

# 2. Instalación de MongoDB Compass
### Descargar el paquete .deb desde:
https://www.mongodb.com/try/download/compass

![image](https://github.com/user-attachments/assets/f591eefb-e8f5-4356-8ab8-037766bce05f)

### En la carpeta que descargaste poner
sudo dpkg -i nombre del archivo.deb

sudo apt-get install -f 
![Captura desde 2025-05-31 16-38-38](https://github.com/user-attachments/assets/f017731e-bb09-4fea-80b8-0b3caa04eb4b)

![image](https://github.com/user-attachments/assets/5b43dffb-4104-4cfe-8ec9-8e3a4d5972f5)





