>User `admin` is created at first startup with password `admin123` !

### 1) Requirements:
* JDK 8+ (Works with Java 12 as well)
* NodeJs + NPM
* Docker for MongoDB-Server (recommended)
* Angular CLI
* VS-Studio Code (recommended)
* IntelliJ (recommended)


### 2.1) Checkout the Project:

`git clone https://github.com/Menschomat/Cashier.git`

### 2.2) Working with backend:

You won't need a db-server anymore, because the config defaults to sqlite!

The backend is am Maven-Project, so make sure you installed all dependencies.

### 2.3) Working with frontend:

The frontend uses npm for packagemanagement. Run `npm install` to install all dependencies. To start the dev-server run `ng serve --proxy-config proxy.conf.json`.