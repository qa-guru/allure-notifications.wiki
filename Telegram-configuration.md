# 1. Telegram bot notification configuration

Current Allure 2 jar: [4.11.1](https://github.com/qa-guru/allure-notifications/releases/tag/4.11.1). Run `java -DconfigFile=notifications/config.json -jar allure-notifications-4.11.1.jar`. The `-Dproject.name=…` snippet below is the old 2.x CLI.

To receive telegram bot notifications, you need to fill in the part of the configuration file referring to telegram

Configuration template for telegram bot notifications:
```
  "telegram": {
    "token": "...",
    "chat": "...",
    "replyTo": ""
  }
``` 

* "token" - Token to access the HTTP API
* "chat" - Bot ID
* "replyTo" - Leave the field blank

Next, let's look at how to get this data

###  1.1. Token
1. Chat with @BotFather and he will give you a bot

<img src="https://user-images.githubusercontent.com/108834841/184680749-1e6b2950-74ad-422a-811f-550464f7e542.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/184680749-1e6b2950-74ad-422a-811f-550464f7e542.png" width="300" height="350" />

2. Remember the <b>token</b> you got from @BotFather
<img src="https://user-images.githubusercontent.com/108834841/184681969-d6cd540b-3d92-4a85-a17a-fb3003c39907.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/184681969-d6cd540b-3d92-4a85-a17a-fb3003c39907.png" width="300" height="350" />

###  1.2. Chat

1. Add bot to your telegram chat (and make it admin)

2. Get <b>telegram chat id</b>, you can find it here -> https://api.telegram.org/botXXX:YYYYY/getUpdates
(replace the XXX: YYYYY with your BOT HTTP API Token you just got from the Telegram BotFather)
<img src="https://user-images.githubusercontent.com/108834841/184687138-ddddd8f4-2f61-4809-baf7-efb74e9f619c.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/184687138-ddddd8f4-2f61-4809-baf7-efb74e9f619c.png" width="800" height="350" />

The final configuration will look like this:
```
  "telegram": {
    "token": "7011306889:BBHJ9-NEi3KUYR2W-nzE2X7e1oMdHEdr9Jw",
    "chat": "654789321",
    "replyTo": ""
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
"-Dchat.id=-1053872341..." \
"-Dbot.token=1265622901:AAHTwGNmvuqc..." \
"-Dproject.name=${JOB_BASE_NAME}" \             <- jenkins environment var
"-Dbuild.launch.name=Some release 2.0" \
"-Dbuild.env=https://prod.your.site" \
"-Dbuild.report.link=${BUILD_URL}" \            <- jenkins environment var
"-Dlang=en" \
"-Denable.chart=true" \
"-Dallure.report.folder=./allure-report/" \
-jar allure-notifications-4.11.1.jar
```

# 4. Telegram bot notification example


<img src="https://user-images.githubusercontent.com/108834841/184690434-40e6cc2a-f200-4aba-8a5d-f15f06d85d80.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/184690434-40e6cc2a-f200-4aba-8a5d-f15f06d85d80.png" width="350" height="400" />