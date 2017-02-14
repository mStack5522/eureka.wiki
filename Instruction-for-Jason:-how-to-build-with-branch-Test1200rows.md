Hi Jason,
Now if you build with branch: **Test1200rows** successfully, you will see 1200 cohorts when you got to https://localhost:8443/eureka-webapp/protected/cohorthome

Here is how you build it:

1. Go to https://github.com/candyam5522/eureka, and clone it with command:
 `git clone https://github.com/candyam5522/eureka.git`

2. Go to where your eureka folder locates, and type command: `git branch`. You should see 2 branches, `Test1200rows` and `master`.
3. Switch to Test1200rows branch with command `git checkout Test1200rows`
4. From you eureka folder, type command `cd eureka-protempa-etl/src/main/resources/tomcat-eureka-config/dbmigration`
   You will see a list of file:
 **`binary-operators-data.csv`**
 **`changelog-performance-testing.xml`**
 **`changelog-single-child-performance-testing.xml`**
 **`cohort-destinations-data.csv`**
 **`cohort-destinations-single-child-data.csv`**
 **`cohorts-data.csv`**
 **`cohorts-single-child-data.csv`**
 **`destinations-data.csv`**
 **`destinations-single-child-data.csv`**
 **`eureka-protempa-etl-changelog.xml`**
 **`literals-data.csv`**
 **`literals-single-child-data.csv`**
 **`nodes-data.csv`**
 **`nodes-single-child-data.csv`**
 **`tomcat7-run-inserts-changelog.xml`** Create a folder on your Desktop, Copy all 11 **csv** files to that folder.
## **Don't open csv files!** Excel has a bug, it will delete data from some csv files if you use your mouse to click to open. If you really want to see the content, use vi command from terminal to see.

5. Modify **`changelog-performance-testing.xml`** file. Open this file, replace **`<loadData>`** tag's **`file`** attribute to the folder you just created.
For example:
This `<loadData file="/Users/miaoai/Desktop/TestingData/destinations-single-child-data.csv"`
should change to
`<loadData file="/Jason's folder location/destinations-single-child-data.csv"` There are 6 **`<loadData>`** tags in this file, replace the **`file`** attribute value in all of them.

6. Modify **`changelog-single-child-performance-testing.xml`** file. 
There are 5 **`<loadData>`** tags in this file, replace the **`file`** attribute value in all of them as above as well

7. Now you are ready to build! go to where your eureka folder locates, type in `mvn clean install` to build, and `mvn tomcat7:run` to run the app. After that, login, go to https://localhost:8443/eureka-webapp/protected/cohorthome, you will see the testing data there.





 