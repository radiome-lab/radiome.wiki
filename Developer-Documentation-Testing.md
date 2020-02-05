For testing the code, we use the [unittest](https://docs.python.org/3/library/unittest.html) TestCase structure to define the test cases.`

Your tests may fall into two categories:
1. Internal Radiome testing
2. Workflow testing

In practice, the main difference between the categories is their place in the directory structure.
For internal testing, one should create the tests under `/tests`. For workflows, tests should be created under `tests` in the workflow folder.

E.g.
1. `/tests/test_execution.py`
2. `/radiome/workflows/anatomical/initial/tests/test_workflow.py`

It is common for the tests to require extra data. In this case, the developer may use the provided testing functionalities to set up the data, downloading it from S3 or DataLad. In any case, the data should not be stored on the code repository.

The following code provides an example of how to set up your data:

```python
from radiome.tests.case import TestWorkflowCase


class TestWorkflow(TestWorkflowCase):

    def setUpData(self):
        # TODO download from S3/DataLad, fill up a resource pool, etc
```

TODO
* Files/folders structure
* Common checks
* Where to store data