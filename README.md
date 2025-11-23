# **Despliegue de Zabbix 7.0 con MySQL 8 usando Docker Compose**

Este proyecto forma parte de mi formación en el Bootcamp de Ciberseguridad Full Stack de KeepCoding.  
El objetivo es desplegar una plataforma completa de **Zabbix 7.0** sobre **MySQL 8**, utilizando Docker y Docker Compose.

El entorno incluye base de datos, servidor Zabbix, frontend web y agente, cada uno en su propio contenedor, con red interna y persistencia.

---

## 🚀 **Tecnologías utilizadas**
- Docker  
- Docker Compose  
- Zabbix 7.0 (Alpine)  
- MySQL 8  
- Redes internas Docker  
- Linux  

---

## 🧩 **Arquitectura del despliegue**

El entorno está formado por:

- Un contenedor **MySQL 8** configurado con:  
  `--innodb-use-native-aio=0`  
- Un contenedor **Zabbix Server**  
- Un contenedor **Zabbix Web (Nginx + PHP-FPM)**  
- Un contenedor **Zabbix Agent**  
- Una **red interna Docker**  
- **Volúmenes persistentes** para datos  

---

## 📦 **docker-compose.yml**

```yaml
version: '3.9'

services:
  mysql:
    image: mysql:8.0
    container_name: zabbix-mysql
    command:
      - --innodb-use-native-aio=0
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbixpass
    volumes:
      - mysql_data:/var/lib/mysql
    restart: always
    networks:
      - zbx-net

  zabbix-server:
    image: zabbix/zabbix-server-mysql:alpine-7.0-latest
    container_name: zabbix-server
    environment:
      DB_SERVER_HOST: mysql
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbixpass
    ports:
      - "10051:10051"
    depends_on:
      - mysql
    restart: always
    networks:
      - zbx-net

  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:alpine-7.0-latest
    container_name: zabbix-web
    environment:
      DB_SERVER_HOST: mysql
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbixpass
      PHP_TZ: Europe/Madrid
    ports:
      - "8080:8080"
    depends_on:
      - mysql
      - zabbix-server
    restart: always
    networks:
      - zbx-net

  zabbix-agent:
    image: zabbix/zabbix-agent:alpine-7.0-latest
    container_name: zabbix-agent
    depends_on:
      - zabbix-server
    restart: always
    networks:
      - zbx-net

networks:
  zbx-net:
    driver: bridge

volumes:
  mysql_data:
▶️ Cómo desplegarlo

En la carpeta donde tengas el archivo docker-compose.yml, ejecuta:

docker compose up -d


Luego accede a la interfaz web:

🔗 http://localhost:8080

Credenciales por defecto:

Usuario: Admin

Contraseña: zabbix

📘 Qué aprendí con este proyecto

Levantar una plataforma completa usando Docker Compose.

Ajustar MySQL para compatibilidad con Zabbix.

Gestionar múltiples contenedores conectados entre sí.

Usar volúmenes para persistencia.

Configurar una plataforma de monitorización profesional.
