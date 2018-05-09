### Current Entropy Sources

1. **Chilean Earthquakes (reported by web):** information given by [Centro Sismológico Nacional](http://www.sismologia.cl/). Currently the system asks for the earthquakes produced in the same day. If the current day is July, 5th of 2017, obtains the information by consulting the following web page: http://www.sismologia.cl/events/listados/2017/07/20170705.html
2. **Tweets:** obtains the latest tweets found using an specific keyword. The current keyword is `cryptography OR privacy OR security OR crypto`.
3. **Radio Universidad de Chile:** 
4. **Ethereum Blockchain:** 
5. **Local Random Value:** generated locally using a hardware random number generator.

### Future (possible) Entropy Sources

1. Astronomic data.
2. Public live videos.
3. Financial data.
4. Meteorological data.

### How to add a new source in the middle of the execution

1. Implement the new extractor in the `collector` project. Test it locally.
2. Add the new source in the `populate_methods.py` file in the `api` project (make sure it uses the same name as the one implemented in the previous step). Test it locally.
3. Stop `collector` in the production enviroment.
4. Execute the following command in the _combiner_ server where `postgres-beacon` is running. Make sure to use the same values as the ones used in the previous steps: `docker exec -it $(docker-compose ps -q postgres-beacon) psql -Upostgres beacon_db -c "INSERT INTO sources VALUES (<next-id>, '<source-name>', 0, 60);"`
5. Start again `collector` running the new configuration.
6. Start again `api` running the new configuration.