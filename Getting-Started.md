Let's get started! Here's information on how to build our project locally and set up the backend APIs and database that **TackleBox** uses.

## Initializing the backend

### Install Docker

Our project uses the PostgreSQL image on Docker for its database. You'll need to make sure you have Docker installed properly on your machine in order to build our project and start using it locally. We'll provide links for the Docker download pages and some resources if you're unfamiliar with the tool.

[Download Docker](https://docs.docker.com/get-docker/)

[Docker Overview](https://docs.docker.com/get-started/overview/)

[PostgreSQL on Docker](https://hub.docker.com/_/postgres)

### Create .env file

In order for the database to initialize, you need to provide a couple of environment variables.

In any text editor, copy and paste the following:

```
POSTGRES_PASSWORD=
POSTGRES_USER=
POSTGRES_DB=
DATABASE_URL=
API_KEY=
```
You'll need to fill each field with a value.

The password field can be any password you'd like. For the user and db fields, we recommend using 'postgres' and 'db' respectively, but this is not necessary.

The URL field contains the DB information in the postgres format. Here's a [link](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING) to information on postgres connection strings if you're unfamiliar.

The API_KEY field contains a unique key from [ipqualityscore's API](ipqualityscore.com/documentation/overview). You'll need to [create an account](https://www.ipqualityscore.com/create-account) to get a free API key to use for yourself.

Once you've correctly filled out each field in the file, save the file to the base repository of the project and name it .env - **if you do not name it properly, the next steps will not work**.

### Start the backend API and initialize the DB

Now, you're ready to initialize the project! Make sure your current directory is the base directory of the local repo, and type ```docker compose up``` into the console. It will take a few moments for the PostgreSQL database server to initialize, but once it's running, you should be able to utilize the features of **TackleBox** fully. Ctrl-C will terminate the Docker image and kill the website server but your database should remain.

## Utilizing the front end and website

Once your database is initialized and your image is running, you can start to use the front end application. More information on the features of **TackleBox** and how to use them can be found on the [How To Use](https://github.com/aidan-lane/TackleBox/wiki/How-To-Use) wiki page.

### Navigate to the website

Just type ``` localhost:8080 ``` into your browser's address bar to get to the website and start using its features. It's that easy!

### Set up the chrome extension

To get the chrome extension working, a few steps need to be taken.

1. Go to the extensions tab in Chrome (puzzle piece in the top right -> manage extensions)
2. Turn on 'developer mode' in the top right
3. Click on 'load unpacked' in the top left
4. Navigate to the repository in your file explorer, and select the front end directory

You should now see the extension. Make sure it's turned on and you can start using it!

