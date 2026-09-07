# 1. Email notification configuration

Current Allure 2 jar: [4.11.1](https://github.com/qa-guru/allure-notifications/releases/tag/4.11.1). Run `java -DconfigFile=notifications/config.json -jar allure-notifications-4.11.1.jar`. The `-Dproject.name=…` snippet below is the old 2.x CLI.

To receive email notifications, you need to fill in the part of the configuration file referring to sending emails

Configuration template for email notifications:
```
"mail": 
{  
    "host": "...",
    "port": "...",
    "username": "...",
    "password": "...",
    "securityProtocol": "...",
    "from": "...",
    "recipient": "..."  
}
``` 
Next, we will consider setting up email notifications using the Gmail service as an example:

* "host" - The SMTP server to connect to (_For Gmail it is "smtp.gmail.com"_)

* "port" - The SMTP server port to connect to (_Use 465_)

* "username" - User to authenticate to the SMTP server (_Use Gmail name_)

* "password" - User's password for authentication. To generate a password, you need:
  1. Go to https://myaccount.google.com/security
  2. Choose "App Passwords"

<img src="https://user-images.githubusercontent.com/108834841/181620306-3762d1f0-b02d-45b1-96b4-0b07c65a4d9d.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/181620306-3762d1f0-b02d-45b1-96b4-0b07c65a4d9d.png" width="550" height="350" />

  3. In the "Select app" field, select "Mail"
  4. In the "Select device" field, select "Windows computer"
  5. Click the "Generate" button

<img src="https://user-images.githubusercontent.com/108834841/181620611-aa6d1695-1765-4a26-86a0-cc20bdd74b35.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/181620611-aa6d1695-1765-4a26-86a0-cc20bdd74b35.png" width="550" height="400" />

  6. Add the generated password to the "password" field of the configuration file

<img src="https://user-images.githubusercontent.com/108834841/181620673-3e3c3cfb-aa74-4407-be47-6561d46a1981.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/181620673-3e3c3cfb-aa74-4407-be47-6561d46a1981.png" width="550" height="400" />

* "securityProtocol": (optional: can be omitted or set to null) - one of the following security protocols:
   * **SSL** - use SSL to connect (make sure the SSL port is used)
   * **STARTTLS** - use of the STARTTLS command (if supported by the server) to switch the connection to a TLS-protected connection before issuing any login commands. If the server does not support STARTTLS, the connection continues without the use of TLS

* "from" - Sender's email (_Use Gmail name_)

* "recipient" - Recipient email (_In the "recipient" field, you can specify a list of email addresses - a@a.a, b@b.b, c@c.c ..._)

The final configuration will look like this:

```
"mail": 
{  
    "host": "smtp.gmail.com",
    "port": "465",
    "username": "mail1@gmail.com",
    "password": "abcqwertyabc",
    "securityProtocol": "SSL",
    "from": "mail1@gmail.ru",
    "recipient": "mail2@mail.com, mail3@mail.com, mail4@mail.com"  
}
``` 

# 2. Adding allure-notifications.jar to your autotests project<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar<br/>
`gradle jar` -> `build/libs/allure-notifications-*.jar`
* Put allure-notifications-*.jar in your in your autotests project root

# 3. Configure Jenkins (for example)
* Install Post build plugin https://plugins.jenkins.io/postbuild-task
* Run .jar in postbuild task, after allure-report is generated (!!!)

<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/jenkins_config.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/jenkins_config.png" width="450" height="400" />

```
java  \
"-Dmessenger=email" \
"-Dmail.host=smtp.gmail.com" \
"-Dmail.port=465" \
"-Dmail.username=noreplyallurereport@gmail.com" \
"-Dmail.password=12345..." \
"-Dmail.to=where@to.send, where@to.send.more" \
"-Dproject.name=${JOB_BASE_NAME}" \             <- jenkins environment var
"-Dbuild.launch.name=Some release 2.0" \
"-Dbuild.env=https://prod.your.site" \
"-Dbuild.report.link=${BUILD_URL}" \            <- jenkins environment var
"-Dlang=en" \
"-Denable.chart=true" \
"-Dallure.report.folder=./allure-report/" \
-jar allure-notifications-2.2.1.jar
```

# 4. Email notification example

<img src="https://user-images.githubusercontent.com/108834841/181620854-df036630-345b-4025-b8ea-4dfef8305919.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/181620854-df036630-345b-4025-b8ea-4dfef8305919.png" width="400" height="400" />

