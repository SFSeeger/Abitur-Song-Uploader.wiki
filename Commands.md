The Abitur Song Uploader provides a variety of commands to manage songs and polls. Below is a list of available commands
along with their descriptions. You can always use `./manage.py help` to see a list of all commands and their usage.

## Running Commands

To run a command, first enter the command line interface of your server where the Abitur Song Uploader is installed. If
you are using Docker, you can access the container's shell using the following command:

> [!INFO]
> If you are using the Docker setup from [[Deployment-using-Docker]], replace `<container_name>` with `app`.

```bash
docker exec -it <container_name> /bin/bash
```

## Song Commands

### `createusers`

Creates user accounts for all students in the database and notifies them via email, giving them their login credentials.
This command requires you to have a running q-cluster and a properly configured email backend.
To run the command make sure to have a csv file with the following format (you may need to copy the file into your
docker container):

> [!IMPORTANT]
> Make sure to use a semicolon (`;`) as the delimiter. The columns `first_name`, `last_name` and `email` are required.

```csv
first_name;last_name;email
John;Doe;jane.doe@example.com
```

Then run the command with the path to the csv file as an argument:

```bash
python manage.py createusers path/to/your/file.csv
```

### `download_songs`

Manually downloads and slices all submitted songs. This command is only required in case you something goes wrong with
the automatic downloading and slicing of songs. Since it downloads the songs in syncrounously, it may take a while to
complete.

### `song_reminder`

Sends a reminder email to all students who have not submitted a song yet. This command requires a properly configured
email backend and a running q-cluster.

### `create_playlist`

Creates a playlist with all submitted songs. The playlist is created in `MEDIA_ROOT/playlist.zip` and contains songs for
all users.
The songs are ordered by last_name and then by first_name.

To run the command you need to specify either the `-y` or `-s` flag to
choose a song used as a default for users who did not submit a song. The `-y` allows you to download a song from YouTube
by providing the URL, while the `-s` flag allows you to specify a local file path to a song on your server.

```bash
python manage.py create_playlist -y <Youtube_URL> <Start_Time_in_seconds> <End_Time_in_seconds> (-e <Username to exclude>)
```

## Poll Commands

### `notify_closing_poll`

Sends a notification email to all users who have not answered a poll that is closing in 5 days. This timeframe can be
adjusted by providing the number of days as an argument:

```bash
python manage.py notify_closing_poll -t 7
```

This command requires a properly configured email backend and a running q-cluster.

## Other Commands

### `remove_unused_files`

Removes all files in the `MEDIA_ROOT` which are not associated with a song or a poll. This can be useful to free up disk
space if you have a lot of unused files. Use with caution, since this command will permanently delete files from your
server.

```bash
python manage.py remove_unused_files
```

### `register_tasks`

Registers or unregisters periodic tasks for the q-cluster. Per default this includes a DB and Media backup every 24
hours as well as a session cleanup and
`notify_closing_poll`. Please refer to the reference  (by adding `--help`) on the command for more details and options.

```bash
python manage.py register_tasks
```