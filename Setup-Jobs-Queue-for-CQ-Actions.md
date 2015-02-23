## Introduction

Setup jobs queue adds ability to to adjust jobs queue type (eg. *Ordered*), number of job retries if action job fails, etc.

To do so:

1. On Author instance go to to *Adobe CQ5 Web Console Configuration | Felix Console*(http://localhost:4502/system/console/configMgr)
2. Find *Apache Sling Job Queue Configuration* and add new entry.
3. Set *Topics* field to `com/cognifide/actions/defaultActionsTopic`.
4. Setup other fields according to your the needs and save

* Please note that if jobs queue won't be setup (or will be setup incorectly) CQ-Actions will use default main jobs-queue which is parallel (in certain circumstances it may be unwanted).

## CQ-Action jobs queue tests

For testing purpose check two files from `/src/test/java` folder :

* `SimpleActionExample.java`
* `CreateActionNodes.groovy`

`SimpleActionExample` must be running on Author instance. (you can simply move it to `src/java`, build and install created JAR as bundle).
`CreateActionNodes` is Groovy script witch creates special nodes under `/content/usergenerated/action/` path in JCR (same as `ActionRegistryService.createActionNode()` method). Adjust parameters in script, run it and check the CQ logs.
