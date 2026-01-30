To fetch data from the database, use the  function `fetch_nv_mic_data()` This function connects to the NORM-VET database and merges data in the correct format. Here, all data, including MIC values are imported. Users will have to supply their password to the database manually when running the function.
The function has the following arguments:


```
server     Name of the server to connect to
database   Name of the database to fetch data from
user       Username for the database connection
password   Password for the database connection, leave blank if pw_prompt = TRUE
pw_prompt  Specifies how the user supplies the database password, TRUE means a prompt will appear, FALSE means the user will supply the password directly

```

Running this function will extract the raw data from the noRmvet database.