## Introduction

We use a dedicated server on Digital Ocean to run the appleseed test suite on each master build. Travis jobs take care of uploading the Linux build to our server and then ask it to run the test suite. The test suite report is then available at [107.170.222.178:8181](http://107.170.222.178:8181/).

## Deploying master builds to a dedicated server

We deploy master builds on a dedicated server. We then use these builds to run the test suite.

### Prepare the server

We first need to add a specific user for deployment on the server:

```sh
sudo user add johnny
sudo passwd johnny
sudo mkdir -p /home/johnny
sudo chown -R johny:johnny/home/johnny
sudo usermod --shell /bin/bash johnny
```

The chosen password for `johnny` will be configured in Travis. Be sure to choose a safe password and never give `sudo` permissions to `johnny`.

### Configure Travis for deployment

- [Travis deployment documentation](https://docs.travis-ci.com/user/deployment/)
- [Travis script deployment documentation](https://docs.travis-ci.com/user/deployment/script/)

Travis needs to know where to deploy and which user/password to use for `ssh`. Define the following variables in [appleseed Travis settings](https://travis-ci.org/github/appleseedhq/appleseed/settings):

- `DEPLOY_FOLDER`, where to deploy on the server. `last_master_build/` will deploy in `/home/johnny/last_master_build/`
- `DEPLOY_PASSWORD`, johnny password
- `DEPLOY_URL`, server name, IP address, or whatever we need to ssh to it
- `DEPLOY_USER`, simply `johnny`
- `DEPLOY_SSS_KEY`, public key of the server

To obtain the public key of the server, run the following:

```sh
ssh-keyscan SERVER_IP && ssh-keygen -F SERVER_IP
```

For more details, see `deploy` in `.travis.yml`.

## Run test scenes on the server 

First, install some dependencies:

```sh
apt-get install python-pip
pip install colorama
```

And then, write a script to run the tests:

```sh

set -x

# We run the tests from the tests scenes folder directory.
# A web server is pointing to this directory to expose the results.
TEST_SCENES_PATH="/home/johnny/build/sandbox/tests/test scenes/"
mkdir -p "$TEST_SCENES_PATH"
cd "$TEST_SCENES_PATH"

# Stop this script if a job is already running.
{
if [ -f ./running.html ]; then
    echo "Job already running."
    exit 0
fi
}

touch running.html
echo "running..." >> running.html

# The build is duplicated in case another build
# is being deployed while we run the tests.

DEPLOY_BUILD="/home/johnny/last_master_build/"
RUN_BUILD="/home/johnny/build/"

# Duplicate the build.
rsync \
    -raz --stats \
    --exclude 'src' \
    --exclude 'docs' \
    --exclude 'cmake' \
    $DEPLOY_BUILD \
    $RUN_BUILD

# Archive last report.
cp report.html last_report.html
cp build_report.txt last_build_report.txt
cp job.txt last_job.txt

# Update build report and show it to the world.
cp ../../../build_report.txt build_report.txt

# Run the tests.
# We use nice to reduce the test job process priority.
APPLESEED_PATH="/home/johnny/build/sandbox/bin/Ship/appleseed.cli"
TESTSUITE_PATH="/home/johnny/build/scripts/runtestsuite/runtestsuite.py"
export LD_LIBRARY_PATH=/home/johnny/build/sandbox/lib/Ship:/home/johnny/build/prebuilt-linux-deps/lib

rm job.txt
nice -n1 python $TESTSUITE_PATH -r -t $APPLESEED_PATH > job.txt 2>&1

rm running.html

set +x

```

To automatically run these tests for new builds, we use `cron` to run this script every 24 hours. The `crontab` needs to be edited with a sudo user:

```sh
$ sudo crontab -u johnny -e
# m h  dom mon dow   command
0 0 * * * sh /home/johnny/run_tests.sh
```

## Show test scenes report online

We use a Docker container with `nginx:alpine`.

```sh
# start_server.sh
# johnny user doesn't have permission to run this script. Run it with a sudo user.


set -x

docker container stop test-scenes-web-result
docker container rm test-scenes-web-result

docker run --name test-scenes-web-result \
        --network host \
        -v /home/johnny/build/sandbox/tests/test\ scenes:/var/www:ro \
        -v /home/johnny/webserver_nginx_conf:/etc/nginx/conf.d:ro \
        -p 8080:8080 \
        -d nginx:alpine
```

```sh
# /home/johnny/webserver_nginx_conf/app.conf

error_log /dev/stdout info;

server {
        access_log /dev/stdout;
        listen 8080;
        listen [::]:8080;

        # Be sure to add the server ip in /etc/hosts.
        server_name localhost;


        location / {
                root /var/www;
                index index.html;
        }
}
```

The test suite report will be available at `http://testsuite.appleseedhq.net:8080/`.

## Install Jenkins on the build server

Although we do not use Jenkins at the moment, the service is already installed on our server.

- [Jenkins Debian package](https://pkg.jenkins.io/debian-stable/)
- [Jenkins download page](https://jenkins.io/download/)

Steps to install Jenkins:

- Add jenkins key to the system: `wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -`
- Add this `deb https://pkg.jenkins.io/debian-stable binary/` to `/etc/apt/sources.list`
- Install Java 8 `sudo apt install openjdk-8-jdk openjdk-8-jre`
- Install jenkins `sudo apt-get install jenkins`
- Go to `http://[SERVER_IP]:8080/` and follow the steps