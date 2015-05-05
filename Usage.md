
To see a help page run:
BitcoinDatabaseGenerator /?

The output will contain a help page that has most of the information you need to get you started:


    Usage:  BitcoinDatabaseGenerator
            [/?] | [<transfer-options>] |
            [/TypeDbSchema] | [<auto-validation-options>]

    <transfer-options>:
            /BlockchainPath path
            [/SqlServerName sql_server_name] /SqlDbName db_name
            [/SqlUserName user_name /SqlPassword pwd]
            [/Threads number_of_threads]
            [/DropDb] [/SkipDbCreate]

    <auto-validation-options>:
            /RunValidation
            [/SqlServerName sql_server_name] /SqlDbName db_name
            [/SqlUserName user_name /SqlPassword pwd]

    /?               Displays this help page.
    /BlockchainPath  Specifies the path to the folder where the blockchain files
                     are stored.
    /SqlServerName   Specifies the name of the SQL Server.
                     Default value: localhost
    /SqlDbName       Specifies the name of a SQL Server database.
    /SqlUserName     Specifies the SQL server user name.
    /SqlPassword     Specifies the SQl server user password.
                     When the SQl server user name and password are not specified,
                     Windows Authentication is used.
    /Threads         Specifies the number of background threads.
                     Default value: the number of logical processors on your
                     system.
                     The valid range is [1-100].
    /DropDb          When specified the database will be dropped and recreated
                     before the blockchain transfer is executed.
    /SkipDbCreate    When specified the database will not be created
                     automatically. Useful if the database is hosted in a way
                     that gives you permissions to the database but not to the
                     SQL Server itself. In a case like that you will need to
                     create the database manually. You may want to consider using
                     /TypeDbSchema to obtain the database schema.
                     /SkipDbCreate and /DropDb cannot be specified together.
    /TypeDbSchema    When specified the database schema will be displayed.
                     You may want to use the command line redirect syntax in
                     order to redirect the output to a file:
                     BitcoinDatabaseGenerator /TypeDbSchema > schema.txt
                     or the pipe syntax to copy the output to the clipboard:
                     BitcoinDatabaseGenerator /TypeDbSchema | clip
    /RunValidation   Runs the application in auto-validation mode.
                     Reserved for development.
                     If you are a developer and make changes to the sources,
                     in addition to the available test automation, you can run
                     the application in auto-validation mode.
                     The application will run certain queries over an existing
                     database, save the results to temporary data files and
                     compare their content against built-in baselines.
                     This test is based on the fact that data once in the
                     blockchain should never change. The built-in baseline data
                     may be updated in future versions as the blockchain grows.