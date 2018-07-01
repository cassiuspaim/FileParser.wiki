This project has the goal of parsing a specific file layout.

The settings for this project are in the directory FileParser/src/main/resources/. 
* log4j2.xml - In this file it is possible to change the settings of log4j2. If you need to find more information about how log4j2 works look at https://logging.apache.org/log4j/2.0/ and to find some best practices look at https://wiki.opendaylight.org/view/BestPractices/Logging_Best_Practices.
* messages.properties - Default resource bundle.
* messages_pt_BR.properties - Brazilian resource bundle.

**CREATING MORE TRANSLATION FILES**

If you need to support more translation files for other languages just create a file with this pattern **messages_LANGUAGE_COUNTRY.properties**. For instance, you can create the files messages_en_US.properties or messages_es_US for english language in USA or spanish in USA.

**UNIT TEST**

This project has some unit tests to avoid some errors. So after any change run the unit tests before the commit to avoid errors in the future. If the code does not have any unit test create the unit tests to it.


