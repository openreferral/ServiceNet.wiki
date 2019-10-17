`pg_dump --host RDSHOSTNAME --port 5432 --username "USERNAME" --format custom --blobs --verbose --file "ServiceNet.backup" "ServiceNet"`

`createdb --host RDSHOSTNAME --username "USERNAME" -W "ServiceNetCopy"`

`pg_restore --host RDSHOSTNAME --port 5432 --username "USERNAME" --dbname "ServiceNetCopy" --verbose "ServiceNet.backup"`


See the ticket for discussion: https://github.com/benetech/ServiceNet/issues/631