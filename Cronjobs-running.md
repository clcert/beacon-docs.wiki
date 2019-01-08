### combiner

- **create backup**: all days at 00:00 creates a postgresql database backup file running the script allocated in `~/beacon-docker/create_db_backup.sh`

- **updates politician**: all days at 00:01 updates the politician of the day calling a python script that lives inside politicians docker container at `/beacon-politicians-app/updater.py`

- **twitter bot**:
    - **best netflix movies**: every thursday and saturday at 20:30 and every sunday at 17:00 `/beacon-twitter-bot/netflix-bot.py`   
    - **oscar winners movies**: every wednesday and friday at 20:30 `/beacon-twitter-bot/oscar-bot.py`
    - **cannes winners movies**: every tuesday at 20:30 `/beacon-twitter-bot/cannes-bot.py`

### cripto

- **beacon chain verifier**: at every hour a python script runs and checks the correctness of the last 60 pulses created by the beacon. For that runs the python script allocated at `/home/cgomez/beacon-verifier/beacon-pulses-verifier.py` using virtualenv. If there is any error, a new line is created in the log allocated in `/home/cgomez/beacon-verifier/verifier-logs.txt`

- **deletes old database backups**: all days at 00:01 removes the database backups older than two days (created by the script running in combiner machine) and moves the remaining backups to another folder that will be removed at the next day.