Consider the following test ID:

> `Test ID: 0000500`

The ID needs to be read as such: `0-00-05-00`

#### Test Field

The first digit corresponds to the test field, which can have 4 different values
- 0 --> Hardware Testing Field
- 1 --> Software Testing Field
- 2 --> Deliverables Testing Field
- 3 --> Processes Testing Field

In this case, the first digit is `0`, corresponding to the hardware field

#### Test Suite

The two following digits correspond to the test suite, which are a family of test suites that usually have a common objective or time frame.

In this example, it is `00`, which corresponds to the Initial Condition Check, which is the check performed upon receiving the hardware.

#### Test Sub-suite

The two following digits `05` represent the test sub-suite, which help break down the test categories even further. 

In the context of "Initial Condition Check", a sub-suite is allocated to each component that needs to be checked at the beginning of the project.

Here, `05` corresponds to the tests linked to the battery component

#### Test number

Finally, the last two digits `00` represent the test number within the sub-suite. In our example, it is a test for compliance of the voltage readings of the battery with its specifications.

Therefore, `Test 0000500` refers to: Hardware > Initial Condition Check > Battery > Voltage Reading Test



