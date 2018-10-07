springboot-ci is the repository

3 branches
develop - current development branch
release - branch for production release
master - branch for hot fixes

jenkins is started locally 
start jenkins on a specific port
java -jar jenkins.war -httpPort=9090

For setting up webhook download ngrok utility to expose jenkins service running locally on the internet
https://ngrok.com/download

e.g http://f7298d7e.ngrok.io

create a new job, select multibranch pipeline

in github select repository -> settings -> wehbooks -> add webhook - > add jenkins webhook url

 http://f7298d7e.ngrok.io/github-webhook

select the type of events to publish events

in case of any 302 errors, take the payload from webhook request and hit it in postman to get 200 status

jenkins detects the repository changes and triggers build, for a open pull request it will trigger pr-merge build and the branch build
