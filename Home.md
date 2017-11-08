# REEEM Database

## Database adapters

Database adapters are python scripts that read in data from a file and write it to a database table.

### [reeem.io](https://github.com/ReeemProject/reeem_db/blob/master/database_adapter/reeem_io.py)

The reeem.io script is needed for each adapter. It contains a method to establish a **database connection** to the reeem PostgreSQL database. In addition it contains a **python logging** function and a special database **scenario log** function.

