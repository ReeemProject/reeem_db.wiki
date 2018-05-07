# REEEM Database

## Database setup

The database setup contains all (SQL) scripts to create the REEEM **database structure**. It is highly oriented on the OEP structure in order to assure compatibility between these databases.
The database setup comprises:
* [[Schema Setup]]
* [[User Management]]
* [[Scenario Log]]
* [[Examples and Templates]]


## Database adapters

Database adapters are (python) scripts that read in data from a file and write it to a database table.

### [reeem.io](https://github.com/ReeemProject/reeem_db/blob/master/database_adapter/reeem_io.py)

The reeem.io script is needed for each adapter. It contains a method to establish a **database connection** to the REEEM PostgreSQL database. In addition it contains a **python logging** function and a special database **scenario log** function.

### [data adapters](https://github.com/ReeemProject/reeem_db/tree/master/database_adapter)

Each REEEM modelling team has a customized **data adapter**. The adapter does not effect the data itself but is used an importer or exporter between the (online) database and a (local) file. There is a [main issue](https://github.com/ReeemProject/reeem_db/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) for each modelling team (with green flag `help wanted`).

* [Database Adapter - TIMES PanEU #4](https://github.com/ReeemProject/reeem_db/issues/4)
* [Database Adapter - EMC2 and EcoSense #7](https://github.com/ReeemProject/reeem_db/issues/7)
* [Database Adapter - EnergyPRO #8](https://github.com/ReeemProject/reeem_db/issues/8)
* [Database Adapter - LEcA #9](https://github.com/ReeemProject/reeem_db/issues/9)
* [Database Adapter - T1 Survey](https://github.com/ReeemProject/reeem_db/issues/10)
* [Database Adapter - MESSAGE #11](https://github.com/ReeemProject/reeem_db/issues/11)
* [Database Adapter - NEWAGE #12](https://github.com/ReeemProject/reeem_db/issues/12)
* [Database Adapter - OSeMOSYS PanEU #13](https://github.com/ReeemProject/reeem_db/issues/13)
* [Database Adapter - PLEXOS #14](https://github.com/ReeemProject/reeem_db/issues/14)

## Data

### File names

The naming of the data files must follow the convention:

**[Date]\_[PATHWAY]\_[MODEL]\_[FRAMEWORK]\_[VERSION]_[I/O]** 

Example: _**2018-01-16_BASE_TimesPanEU_FrameworkV2_DataV1_Input.xslx**_

**[Date]** 
YYYY-MM-DD. (ISO 8601) Use the hyphen (-) to separate years, months and days.

**[PATHWAY]**
Name of the pathway. As of now (document to be kept updated)

**[MODEL]**
Name of the model/tool.

**[FRAMEWORK]**
FrameworkVn. It refers to the improved modelling frameworks.

**[VERSION]**
DataVn. Necessary since the pathway, the model and the framework may be the same, but some inputs may have been tweaked/corrected. 

**[I/O]**
Input or Output.

### Data structure [#5](https://github.com/ReeemProject/reeem_db/issues/5)

Each data set (table) needs at least these columns [datatype]:

* **nid** - A unique id per sheet or file [integer]
* **region** - Country code (iso_2) [text]
* **schema** - Database schema (supply, demand, economy, ...) [text]
* **field** - Quite flexible I (Power, Heat, Mobility, Demands, ...) [text]
* **category** - Quite flexible II (Technology, ...) [text]
* **year** - YYYY [integer]
* **indicator** - Parameter name [text]
* **value** - number [double precision]
* **unit** - unit abbreviation [text]
* **aggregation** - Single or sum (for a category) [boolean]
* **source** - Where does the value come from [text]

In addition there are some fields added automatically:

- id (unique table id) [serial]
- Pathway (From folder structure) [text]
- Version (From TIMES Version) [text]
- Updated (now()) [timestamp]


### Paths

The database adapters are using relative file paths. In order to assure a successful run on different machines the folder structure has to be followed!
1. Clone the **reeem_db** repository -> [HELP](https://help.github.com/articles/cloning-a-repository/)
1. Make a copy of the **Model_Data** folder and insert into folder **database_adapter** -> see [#15](https://github.com/ReeemProject/reeem_db/issues/15)
1. Execute adapter from repository

Warning: Do not add data to git!

### Folder structure [#15](https://github.com/ReeemProject/reeem_db/issues/15)

![reeem_folder_structure](https://user-images.githubusercontent.com/14353512/35566590-373ef95c-05c2-11e8-91d8-08e46b22f255.png)

## Database views [#29](https://github.com/ReeemProject/reeem_db/issues/29) with jupyter notebooks

The data can be selected and filtered using views. These views are written in SQL and are executed in the database.
As additional service, the RLI has gathered visualisation scripts in jupyter notebooks. To run them on your computer you have to create an according environment. We do that with anaconda (which you have to install). There are additional requirements to run the notebooks. Therefore you have to execute the following commands (only once - when you run them again you start with the "activate" command):

### Create conda environment

`open cmd` <br>
`cd ...\reeem_db\database_views\reeem_jupyter\` <br>
`conda env create -f requirement_reeem-vis.yml` <br>
`conda info --envs` <br>

### Run Jupyter Notebooks

`open cmd` <br>
`cd ...\reeem_db\database_views\reeem_jupyter\` <br>
`activate reeem-vis` <br>
`jupyter notebook` <br>


* 1: One indicator for one region in one pathway over time (LinePlot)
* 2: One indicator for one region in different pathways over time (LinePlot)
* 3: One indicator for all regions in one pathway over time (LinePlot, StapelPlot)

to execute the code in the notepads you have to push enter+shift