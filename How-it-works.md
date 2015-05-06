BitcoinDatabaseGenerator is a Windows command line tool. Running:  
`BitcoinDatabaseGenerator /?`  
will show a [[help page|Usage]] that has all the information you need to get started. 

Here are a few more details about what the tool does during processing. There are two important scenarios:

**The first run**  
The tool is run for the first time. The application detects that the database specified in the command line parameters does not exist. The following steps are performed:  
* The Database is created and its schema is setup. 
* Database indexes are disabled to speed up the data transfer.
* Data is transferred from all the blockchain files to the database. 
To achieve a high performance for the transfer,  data is copied using SQL bulk copy and the copy process is distributed on multiple threads. 
* Database indexes are rebuilt.
* Stale blocks are detected and deleted from database.
* Direct links between transaction inputs and their source outputs are calculated and set in the database. This is an important step that can significantly improve the performance of certain SQL queries. In the blockchain, the transaction outputs are consumed by subsequent transaction inputs. A transaction input knows the hash of the transaction that is the source transaction. The input also knows the index of the source output from the source transaction. At this stage or the transfer, for each input, based on the hash of the source transaction and the index of the source output, the output Id (the primary key in the output table) is calculated. In the database, each transaction will have the output Id of its source output. SQL queries that will need to link an input to its source output will be easier to write and have better performance. 
* The database log files are shrunk.

**A subsequent run**  

In this case an incremental process takes place. The following steps are performed:

* The tool will detect the last blockchain file that was transferred in the previous session. It will delete from the database all rows that originated from that blockchain file.
* Data is transferred  transfer from all the new blockchain files starting with the one that was determined at the previous step. 
* Stale blocks are detected and deleted from database.
* Direct links between transaction inputs and their source outputs are calculated and set in the database. 
* The database log files are shrunk.

