Welcome to the githubarchive-parsing wiki!

Use parse_gha.py to pull down and insert each new hour from the archive.
```shell
python parse_gha.py <date>
```
Where <date> is of the format YYYY-MM-DD-HH.


Use parse_gha_without_wget.py to insert files already on your computer. (get_day.py and get_month.py insert a day and month's worth of files respectively).

#### Cron Job
Run the parse_gha.py script hourly with:
```bash

```