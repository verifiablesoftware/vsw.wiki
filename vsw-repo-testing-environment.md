# About
The testing environment is a basic Docker container built on top of Ubuntu 18.04 and populated with the necessary extras to run tests.

# Operation
The testing environment consists of two management scripts  and individual shell scripts to perform test cases.

The first script, **run**, builds the Docker image. Without parameters it runs the second script inside the container, but can be given a custom command to run inside the container as well. This script also contains two configuration parameters for defining the container version number and the vsw client version used for running the tests.

The second script, **tests**, executes each of the scripts containing the test cases, catches their return values and reacts to them. If a test case fails, the script also shows the contents of the client logs in order to aid problem solving.

The testing scripts are performed in numerical order, so they're named [number][number]-[descriptive-name]. The very first script run, 00-environment-info, displays some relevant information about the operating environment such as the TTY used and the vsw client version.

Each test script needs to start with the following two lines to enable some helper functions and to set some variables crucial to each of the test cases.

`#!/bin/bash`

`source $(dirname $0)/functions`

## Tip: running commands with timeout

If a command in a test script seems to get stuck, you can get around it in two ways. The first is to use the Unix **timeout** command:

`timeout 60 test-command`

This only works for commands that are not internal to the Bash shell, and it also seems to get stuck itself from time to time, so there's a workaround helper function, **waitfor**. Here's an example of using it:

`RESPONSE="$(test-command)" &`

`waitfor 60 $! || fail "command timed out, error $?"`

We capture the output of our test command (run in a sub shell on background) into variable RESPONSE. We then wait 60 seconds for the PID of the sub shell to disappear, and if it won't, we exit with an error message.

