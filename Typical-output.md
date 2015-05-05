
**The first run**

Here is a typical output corresponding to the first run:

    BitcoinDatabaseGenerator 1.0 [DEBUG]
    Active threads: 8

    Database "BitcoinBlockchain" was created.
    Database indexes were disabled.

        File: blk00000.dat. Copy completed in   9.060 seconds.
        File: blk00001.dat. Copy completed in   6.632 seconds.
        ... <lines omitted> ...
        File: blk00261.dat. Copy completed in   7.100 seconds.
        File: blk00262.dat. Copy completed in   7.050 seconds.
        File: blk00263.dat. Copy completed in   7.212 seconds.
        File: blk00264.dat. Copy completed in  23.375 seconds.

    Database indexes were rebuilt successfully in 604.394 seconds.
    One stale block was found and deleted in 141.948 seconds
    Setting direct links: inputs to source outputs completed in 2797.052 seconds.
    Shrinking database files completed in 9.996 seconds.

    Processing summary:

                 Block files:            265
                      Blocks:        354,897
                Transactions:     67,584,255
          Transaction Inputs:    171,554,459
         Transaction Outputs:    190,206,809

         Pre processing time:      0.953 seconds
        Blockchain copy time:   1863.500 seconds
        Post processing time:   3553.393 seconds
       Total processing time:   5417.846 seconds

       On average a blockchain file was copied in 7.032 seconds.

    Database information:

                 Block Files:            265
                      Blocks:        354,896
                Transactions:     67,582,788
          Transaction Inputs:    171,551,105
         Transaction Outputs:    190,202,758


**A subsequent run**

Here is a typical output corresponding to a subsequent run:

    BitcoinDatabaseGenerator 1.0 [DEBUG]
    Active threads: 8

    Database "BitcoinBlockchain" will be updated.
    Deleting from database data about blockchain file: blk00264.dat
    Database indexes were disabled.

        File: blk00264.dat. Copy completed in  23.333 seconds.

    Database indexes were rebuilt successfully in 410.336 seconds.
    No stale blocks were found. The search took 25.521 seconds.
    Setting direct links: inputs to source outputs completed in 60.490 seconds.
    Shrinking database files completed in 95.723 seconds.

    Processing summary:

                 Block files:              1
                      Blocks:             98
                Transactions:         62,458
          Transaction Inputs:        182,739
         Transaction Outputs:        236,252

         Pre processing time:      6.378 seconds
        Blockchain copy time:     23.334 seconds
        Post processing time:    592.072 seconds
       Total processing time:    621.784 seconds

       On average a blockchain file was copied in 23.334 seconds.

    Database information:

                 Block Files:            265
                      Blocks:        354,896
                Transactions:     67,582,788
          Transaction Inputs:    171,551,105
         Transaction Outputs:    190,202,758

