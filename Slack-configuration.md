# 1. Slack notification configuration

Current Allure 2 jar: [4.11.1](https://github.com/qa-guru/allure-notifications/releases/tag/4.11.1). Run `java -DconfigFile=notifications/config.json -jar allure-notifications-4.11.1.jar`. The `-Dproject.name=…` snippet below is the old 2.x CLI.

To receive Slack notifications, you need to fill in the part of the configuration file referring to Slack

Configuration template for Slack notifications:
```
"slack": {
    "token": "...",
    "chat": "...",
    "replyTo": ""
}
``` 
* "token" - Bot user OAuth token
* "chat" - An ID or channel name that represents a channel, private group, or IM channel to send the message to.
* "replyTo" - Leave the field blank

Next, let's look at how to get this data

###  1.1. Token
1. Go to https://api.slack.com/apps and click "Create New App" <br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_1.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_1.png" width="600" height="400" />


<br/>2. Give name for your app and select your Workspace <br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />


<br/>3. Open your app, go to OAuth & Permissions. Grant permissions **chat:write**, **files:write** <br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_3.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_3.png" width="550" height="550" />

<br/>4. Install it to your Workspace

<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_4.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_4.png" width="600" height="500" />

<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_5.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_5.png" width="600" height="500" />

<br/>5. Remember **Bot user OAuth token** <br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_6.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_6.png" width="600" height="500" />

###  1.2. Chat
1. Create new channel in your Workspace (This is value for "chat")<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_7.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_7.png" width="600" height="500" />
<br/>
<br/>
2. Go to APP profile and add it to channel<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_9.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_9.png" width="600" height="500" />

<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_10.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_10.png" width="600" height="500" /><br/>

The final configuration will look like this:
```
  "slack": {
    "token": "xoxb-3999983300007-3888860300000-TSQbRtj9XqWeRTyPsZQ3FGD6",
    "chat": "allure_test",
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
* Run .jar in postbuild task, after allure-report is generated (!!!)<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/jenkins_config.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/jenkins_config.png" width="450" height="400" />

```
java  \
"-Dchat.id=#allure_notifications_channel" \
"-Dbot.token=xoxb-1687076169986-..." \
"-Dproject.name=${JOB_BASE_NAME}" \             <- jenkins environment var
"-Dbuild.launch.name=Some release 2.0" \
"-Dbuild.env=https://prod.your.site" \
"-Dbuild.report.link=${BUILD_URL}" \            <- jenkins environment var
"-Dlang=en" \
"-Denable.chart=true" \
"-Dallure.report.folder=./allure-report/" \
-jar allure-notifications-2.2.1.jar
```

# 4. Slack notification example

<img src="https://user-images.githubusercontent.com/108834841/184700836-d7fb2dae-38dd-45f3-89bc-de4e78dc719d.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/184700836-d7fb2dae-38dd-45f3-89bc-de4e78dc719d.png" width="650" height="400" />

