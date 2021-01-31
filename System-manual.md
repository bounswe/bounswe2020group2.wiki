# System manual

## Deploy on AWS 

### Requirements

* Docker

* Linux

* AWS

* gpg (GPG_PASSWORD is stored in Github Secrets)

* git

* Create an EC2 instance

  ### Steps

  

* Make sure that the EC2 instance has for name "instance"

* Make sure that it has the ports 80 (frontend), 8000 (backend) and 5432 (postgres) open in its Security Policy

* SSH into the instance and install Docker 

* CD into the repo

* Execute the following:

```sh
./copy_backend_secrets.sh && ./encrypt_secrets.sh
```

* Merge master to deploy and push
* The .github/workflows will execute when pushed to deploy

## Deploy on your local

### Requirements

* Docker
* Linux
* git

### Steps

To build the images from scratch please follow the commands below:
**IMPORTANT**: For the purposes of testing, you can download the docker images from the drive link and continue from Step 4.

1. Clone the repo to your local and switch into it

```sh
git clone https://github.com/bounswe/bounswe2020group2 && cd bounswe2020group2
```

2. Download and copy .env.production and .env.development to ecommerce/backend

```sh
cp .env.development ecommerce/backend
cp .env.production ecommerce/backend
```

3. Build the backend and frontend images

```sh
docker build ecommerce/frontend -t frontend --build-arg REACT_APP_API_URL="http://localhost:8000"
docker build ecommerce/backend -t backend
```

4. Load docker images (skip if you are not in testing)

```sh
docker pull postgres
docker load -i frontend.tar.gz
docker load -i backend.tar.gz
```

5. Run and setup/restore database

```sh
docker run --name database --net=host -e POSTGRES_PASSWORD=admin postgres
docker cp dump.sql database:/
docker exec database psql -U postgres -f /dump.sql
```

6. Run backend

```sh
docker run --name backend --net=host -e DEBUG=False -e DB_HOST=localhost backend
```

7. Run frontend

```sh
docker run --name frontend --net=host frontend
```

8. Open the browser and go to http://localhost