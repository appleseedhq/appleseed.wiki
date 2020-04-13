## Deploying master builds to a dedicated server

We deploy master builds on a dedicated server. We then use this build to run test scenes.

### Prepare the server

We first need to add a specific user for deployement on the server.

```sh
sudo user add johny
sudo passwd johny
sudo mkdir -p /home/johny
sudo chown -R johny:johny /home/johny
```

The chosen password for `johny` will be configured in travis. Be sure to choose a safe password and never give `sudo` permissions to `johny`.

### Configure Travis for deployement

- [Travis deploy documentation](https://docs.travis-ci.com/user/deployment/)
- [Travis script deploy documentation](https://docs.travis-ci.com/user/deployment/script/)

To make the travis deployement behave correctly, travis need to know where to deploy and with which user/password. Define the following variables in [appleseed travis settings](https://travis-ci.org/github/appleseedhq/appleseed/settings):

- `DEPLOY_FOLDER`, where to deploy on the server. `last_master_build/` will deploy in `/home/johny/last_master_build/`
- `DEPLOY_PASSWORD`, johny password
- `DEPLOY_URL`, server name, ip, or whatever we need to ssh on it
- `DEPLOY_USER`, simply `johny`
- `DEPLOY_SSF_KEY`, public key of the server. Obtained with `ssh-keyscan SERVER_IP && ssh-keygen -F SERVER_IP`
107.170.222.178\ ecdsa\-sha2\-nistp256\ AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBEzr1mOanv0uDIyIhEt4Wc2siSAo6tHqzmZSD5kzn\+h2BAyb\+y0KJEeqJfNUWbZxw\/HFgaqW07KPkEevk\+xCFK0\=

See `deploy` in `.travis.yml`.

## Run test scenes on the server 

First, install some dependencies.

```sh
apt-get install python-pip
pip install colorama
```

Then create a folder dedicated so that we can easily show the test report online.

```sh
mkdir -p /home/johny/test_scenes_result
```

Go there and run the tests.

```sh
cd /home/johny/test_scenes_result
python /home/johny/last_master_build/scripts/runtestsuite/runtestsuite.py -r -t /home/johny/last_master_build/sandbox/bin/appleseed
```

## Show test scenes report online

We use a docker container with `nginx`.

```sh
docker run --name test-scenes-web-result -v /home/johny/test_scenes_result:/usr/share/nginx/html:ro -p 8181:80 -d nginx
```

The test scenes report will be accessible under `SERVER_IP:8181/report.html`.

## Install Jenkins on the build server

We do not use Jenkins at the moment. Although, the service is already installed on our server.

- [Jenkins Debian package](https://pkg.jenkins.io/debian-stable/)
- [Jenkins Download page](https://jenkins.io/download/)

Steps to install Jenkins:

- Add jenkins key to the system : `wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -`
- Add this `deb https://pkg.jenkins.io/debian-stable binary/` to `/etc/apt/sources.list`
- Install Java 8 `sudo apt install openjdk-8-jdk openjdk-8-jre`
- Install jenkins `sudo apt-get install jenkins`
- Go to `http://[SERVER_IP]:8080/` and follow the steps