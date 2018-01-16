Running seed:

`heroku run npm run db seed:run --app cobuy-tapin`

Running migrations:

`heroku run npm run db migrate:latest --app cobuy-tapin`

List backups:

`heroku pg:backups --app cobuy-tapin`

Get URL for previous DB backup:

`heroku pg:backups:url <backupId> --app cobuy-tapin`

Restore previous backup:

`heroku pg:backups:restore <backupId> <backupURL> --app cobuy-tapin`