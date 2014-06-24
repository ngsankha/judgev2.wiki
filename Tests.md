The judge uses a test suite written from scratch. To run the tests use the following command:

    node test.js

## Writing new tests

To write new test, you would prabably have to touch 3 files:
* `tests/db-tests.js`: You need to add your test case in the switch-case command that will output the correct program. This acts as a dummy database handler.
* `tests/testWhatever.js`: Take a look at other files to see what they are doing. You will need to send a message that triggers the case you added to `db-tests.js`.
* `test.js`: Add the name of the above file to the `tests` array. This will automatically run the test case.