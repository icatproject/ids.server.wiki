# Purpose
This page is aimed at developers. It does not tell you how to install or use ids.server but how to test any modifications you may make. The build and test relies upon maven - so there is a pom.xml in the top directory. You may choose to develop with an IDE; both Eclipse and NetBeans work with maven however no artefacts from these IDEs are stored in GitHub.
# What to do
Install an icat.server configured as described at https://github.com/icatproject/icat.server/wiki

Install an ids.storage_test. This is a variant of the ids.storage_file which has never been released as it is only used in development. It reads from a file ~/reliability which contains a number between 0.0 and 1.0 giving the probability that a requested operation will succeed. If it is zero then all calls will generate IOExceptions. The reliability file is modified as needed by the tests. In practice it is only set to 0 or 1 as tests with indeterminate results are difficult to write.
  
Install an ids.server

When you run maven it will attempt to deploy to glassfish. For this to work you must have asadmin in your path and have one domain configured to run on port 4848. It is deployed with --force=true so that it should overwrite anything currently deployed. Tests are for three different configurations: _one_ which is single level, _two_ which is two level with the archive stored as datasets and _twodf_ where the archive is stored as datafiles. The system is reconfigured as necessary when the tests are run by writing files to a dedicated install directory (src/test/install) and running setup from that folder. The property files that are used are derived from files in src/test/resources. There should be a file test.properties in that directory. If not copy test.properties.example and edit it. You should only need to alter `glassfish` and `updownDir` 

Rather than running mvn install you may prefer to run mvn install -DskipTests and then run the tests from your IDE in which case you should ensure that serverUrl,javax.net.ssl.trustStoreluceneUrl and containerHome are set as system properties. When running from maven, the properties are taken from the ~/.m2/settings.xml as environment variables and passed into the tests as system properties. 
