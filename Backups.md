# MongoDB
To perform a mongodump of the entire database. Here is an back-up script. Note that this particular script runs webgme inside a docker container. If using any other deployment strategy (e.g. systemd) make sure to stop and restart the server with commands like `sudo systemctl stop webgme` and `sudo systemctl start webgme`.

Also note that this script only creates the back-up on the same machine. You'd probably want to put it on a different machine (or use it as is if the entire VM you're running is being backup-up).

```shell
PREFIX=webgme
DB_NAME=webgme

time_stamp=$(date +%Y%m%d_%H%M%S)
folder_name=/home/ubuntu/${PREFIX}_${time_stamp}
zip_file=${PREFIX}_${time_stamp}.tar.gz
zip_path=/home/ubuntu/${PREFIX}_${time_stamp}.tar.gz

mkdir $folder_name

DOCKER_CONTAINER=$(docker ps -f "name=${PREFIX}" -q)
echo "container $DOCKER_CONTAINER"

if [ -z "$DOCKER_CONTAINER" ]; then
  echo "No ${PREFIX} container running"
else
  docker stop $DOCKER_CONTAINER
  sleep 10
fi

mongodump -d ${DB_NAME} -o $folder_name
tar -cvzf $zip_path $folder_name
rm -rf $folder_name

if [ -z "$DOCKER_CONTAINER" ]; then
  echo "No ${PREFIX} container was running"
else
  docker start $DOCKER_CONTAINER
fi
```

# Blob-storage
In addition to backing up the database, if you rely on blob artifacts in your model, you need to back-up the blob-storage. Assuming you're using the file-sytem blob-storage:
```shell
PREFIX=webgme
BLOB_DIR=/home/ubuntu/webgme/blob-local-storage

time_stamp=$(date +%Y%m%d_%H%M%S)
zip_path=/home/ubuntu/${PREFIX}_blobstorage_${time_stamp}.tar.gz

# stop server

tar -cvzf $zip_path $folder_name

# start server
```