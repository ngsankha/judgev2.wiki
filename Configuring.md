The options to configure the judge are described here:

### config.json
This file has the general options about the behaviour of the judge.

* `slavePort`: The port on which the slave servers will listen.
* `masterIP`: The IP address of the master server.
* `masterPort`: The port on which the master server is listening from slaves.
* `extPort`: The port on which the master is listen for external requests for judging.
* `dbHandler`: The database handler plugin you would want to use for handling your database with the judge.
* `languages`: This is a list of all the languages supported by the judge and their corresponding handler file.

### slaves.json
This file lists the slaves that the master should connect to. The structure of the file should be self explanatory.