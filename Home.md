Java Dependencies:

Java JDK - Download Link: https://www.oracle.com/java/technologies/downloads/

Add Environment Variables: (Under System Variables)
Java Path: 'JAVA_HOME' = 'C:\Program Files\Java\jdk-21.0.1'
Java Bin Path: 'Path' = '%JAVA_HOME%\bin'
Run command propmt: 'java -version'
Something similar to below is displayed:
"java version "21.0.1" 2023-10-17 LTS
Java(TM) SE Runtime Environment (build 21.0.1+12-LTS-29)
Java HotSpot(TM) 64-Bit Server VM (build 21.0.1+12-LTS-29, mixed mode, sharing)"

*****************************************************************************************************
Git Setup:
Google Git setup for Windows -- commands and installer files available.
-----------------------------------------------------------------------------------------------------
EGit Setup:

1) Help --> Eclipse Market place --> Install/Update Egit for Eclipse
2) Window --> Preference --> Version Control(Team) --> Git --> Configuration
Enter user details: email and name --> Apply and Close

Git Commands:

To push code repository and structure from local to GIT repository: (User 1)
git config --global user.name dhanesh299
git config --global user.email dhanesh299@gmail.com
git init
git add *
git status
git commit -m message
git remote add origin https://github.com/dhanesh299/SeleniumPractice.git
git push origin master

To clone existing code repository and structure from GIT repository to Local and push changes: (User 1)
git clone https://github.com/dhanesh299/SeleniumPractice.git
(make changes)
git add *
git status
git commit -m message
git remote add origin https://github.com/dhanesh299/SeleniumPractice.git
git push origin master

To pull latest codes from: (after the GIT repository and Local repository are connected)
git pull origin master

Branches:
git checkout -b qabranch --> create new branch
git branch --> check current branch
git checkout master --> switch to master branch
git checkout qabranch --> switch to qabranch branch
git push origin qabranch --> push code to qabranch
git checkout master
git merge qabranch - merges current branch (master) with qabranch

To drop all changes and commits (Fetches latest history from server. Points local master branch to current date)
git fetch origin
git reset --hard origin/master

*****************************************************************************************************
Selenium Dependencies:

JAR Files:
Download Selenium Jar files for Java: https://www.selenium.dev/downloads/
Eclipse Project (Right Click) --> Properties --> Java Build Path --> Class Path --> Add External JARs --> Select all jar files under all the folders inside the downloaded package

*****************************************************************************************************
Web Driver dependencies:

(Latest Selenium JAR package contains drivers for 4 main browsers - Chrome, Firefox, Edge and Safari by default; Note date: Nov 27,2023. Hence, Code Line 1 is not necessary)

Chrome driver - https://googlechromelabs.github.io/chrome-for-testing/
Select and download the appropriate chromedriver version.

Code line 1 - to set up web driver for Chrome - 
System.setProperty("webdriver.chrome.driver.","C:\\My Folder\\7-Learning\\QA\\Dependencies\\Web Drivers\\Chrome\\chromedriver-win64\\chromedriver.exe");

Code line 2 - to declare a Chrome driver - 
WebDriver driver=new ChromeDriver();

Similarly do for the other browsers. 

*****************************************************************************************************
TestNG Dependencies:

TestNG Plugin for Eclipse - Install from Eclipse market place (OR) copying URL from testng.org to Eclipse.
(See maven section for maven dependencies for TestNG)





*****************************************************************************************************
Maven Dependencies:

Download Maven setup file -->
Maven Download link:  

Add Environment Variables: (Under System Variables)
Maven Path: 'MAVEN_HOME' = 'C:\My Folder\Eclipse\Maven\apache-maven-3.8.1'
Maven Bin Path: 'Path' = '%MAVEN_HOME%\bin'
-----------------------------------------------------------------------------------------------------
pom.xml Dependencies: (updated - 01/12/2023)

<!-- Selenium - Java-->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- Selenium - Web Driver Manager -->
<!-- https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager -->
<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>5.6.2</version>
</dependency>

<!-- Selenium - Chrome Driver -->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-chrome-driver</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- Selenium - Firefox Driver-->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-firefox-driver -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-firefox-driver</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- Selenium - Edge Driver-->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-edge-driver -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-edge-driver</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- TestNG -->
<!-- https://mvnrepository.com/artifact/org.testng/testng -->
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>7.8.0</version>
    <scope>test</scope>
</dependency>

<!-- Cucumber - Java -->
<!-- https://mvnrepository.com/artifact/io.cucumber/cucumber-java -->
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-java</artifactId>
    <version>7.14.1</version>
</dependency>

<!-- Cucumber - TestNG -->
<!-- https://mvnrepository.com/artifact/io.cucumber/cucumber-testng -->
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-testng</artifactId>
    <version>7.14.1</version>
</dependency>
 
<!-- Log4j - Core -->
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-core -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.22.0</version>
</dependency>

<!-- Log4j - API -->
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-api -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.22.0</version>
</dependency>

<!-- Apache Commons - File Utilities -->
<!-- https://mvnrepository.com/artifact/commons-io/commons-io -->
<dependency>
    <groupId>commons-io</groupId>
    <artifactId>commons-io</artifactId>
    <version>2.15.1</version>
</dependency>

<!-- Extent Reports - by AventStack -->
<!-- https://mvnrepository.com/artifact/com.aventstack/extentreports -->
<dependency>
    <groupId>com.aventstack</groupId>
    <artifactId>extentreports</artifactId>
    <version>5.1.1</version>
</dependency>

<!-- -->
<!-- -->
<!-- -->
<!-- -->
<!-- -->



*****************************************************************************************************
Jenkins:
Donwload Jenkins from 




