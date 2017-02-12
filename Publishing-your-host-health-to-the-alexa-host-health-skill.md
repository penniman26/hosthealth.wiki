#How it works

You configure your computer to send your disk space and CPU load metrics to https://kwydc0d3o7.execute-api.us-east-1.amazonaws.com/prod/ using the below commands. Then you enable the host health alexa skill, and then say "alexa, ask host health to add a host {your alphanumeric host ID of length 12}" to associate your alexa account with the published data. Then we know which host data to use when you ask host health for a report.
##System Requirements

This does not work for PC windows at the moment. Please feel free to update this doc with a windows client if you develop one.

These commands have been verified for Mac OS X Sierra and Linux RHEL 5. It should work the same on any other posix system.
##Publishing your host health

####Publish your host health once:
After substituting an alphanumeric ID of length 12 for the HOST_ID value, and after substituting the name of your host you'd like alexa to use for the value of HOST_NAME, you may run the below command to post your host health once, or follow the [install it to publish your host health every 1 or 15 minutes section](https://github.com/penniman26/hosthealth/wiki/Publishing-your-host-health-to-the-alexa-host-health-skill#install-it-to-publish-your-host-health-every-1-or-15-minutes) "install it to publish your host health every x minute(s)" instructions to keep your host health data up to date for alexa to read back to you.

From your Mac or Linux terminal:

It may be easier to paste the below code into textEdit and modify the values there before pasting to the terminal.

    # be sure to substitute an alphanumeric ID of length 12 for the HOST_ID value and
    # the friendly name of your host for the value of HOST_NAME. The friendly name is
    # only used when rending responses to your utterances to host health alexa skill.
    HOST_NAME="Home Desktop" \
    && HOSTID="123456789012" \
    && loadPast1Min=`uptime | grep -ohe 'average.*' | sed 's/,//g' | awk '{ print $2}'` \
    && diskSpaceUsed=`df | sed -n '2p' | awk '{print $3}'` \
    && diskSpaceTotal=`df | sed -n '2p' | awk '{print $2}'` \
    && curl -H "Content-Type: application/json" -d \
    '{"HostId":"'$(echo $HOSTID)'","diskSpaceTotal":"'$(($diskSpaceTotal/2/1024/1024))'GB","diskSpaceUsed":"'$(($diskSpaceUsed/2/1024/1024))'GB","loadPast1Min":"'$(echo $loadPast1Min)'","friendlyName":"'"$(echo $HOST_NAME)"'","version":"1.0"}' \
    https://kwydc0d3o7.execute-api.us-east-1.amazonaws.com/prod/
####Install it to publish your host health every 1 or 15 minutes:

From your Mac or Linux terminal:

    crontab -e

(That opens a VIM editor. Type ":set paste" without the quotes, then type "i" without the quotes. Then paste in the below text and type escape key, ":", "w", and "q" without the quotes. You may need to press enter again to exit.)

Be sure to substitute an alphanumeric ID of length 12 for the HOST_ID value and the friendly name of your host for the value of HOST_NAME. The friendly name is only used when rending responses to your utterances to host health alexa skill. It may be easier to paste the below code into textEdit and modify the values there before pasting to the terminal.

Every 1 minute:

    */1 * * * * HOST_NAME="Home Desktop" && HOSTID="1234567890ab" && loadPast1Min=`uptime | grep -ohe 'average.*' | sed 's/,//g' | awk '{ print $2}'` && diskSpaceUsed=`df | sed -n '2p' | awk '{print $3}'` && diskSpaceTotal=`df | sed -n '2p' | awk '{print $2}'` && curl -H "Content-Type: application/json" -d '{"HostId":"'$(echo $HOSTID)'","diskSpaceTotal":"'$(($diskSpaceTotal/2/1024/1024))'GB","diskSpaceUsed":"'$(($diskSpaceUsed/2/1024/1024))'GB","loadPast1Min":"'$(echo $loadPast1Min)'","friendlyName":"'"$(echo $HOST_NAME)"'","version":"1.0"}' https://kwydc0d3o7.execute-api.us-east-1.amazonaws.com/prod/  >/dev/null 2>&1

Or 15 minutes:

    */15 * * * * HOST_NAME="Home Desktop" && HOSTID="1234567890ab" && loadPast1Min=`uptime | grep -ohe 'average.*' | sed 's/,//g' | awk '{ print $2}'` && diskSpaceUsed=`df | sed -n '2p' | awk '{print $3}'` && diskSpaceTotal=`df | sed -n '2p' | awk '{print $2}'` && curl -H "Content-Type: application/json" -d '{"HostId":"'$(echo $HOSTID)'","diskSpaceTotal":"'$(($diskSpaceTotal/2/1024/1024))'GB","diskSpaceUsed":"'$(($diskSpaceUsed/2/1024/1024))'GB","loadPast1Min":"'$(echo $loadPast1Min)'","friendlyName":"'"$(echo $HOST_NAME)"'","version":"1.0"}' https://kwydc0d3o7.execute-api.us-east-1.amazonaws.com/prod/  >/dev/null 2>&1

###Who are Penny and Sydney?

They are great dogs named after the song Penny Lane by the Beatles ([wikipedia link](https://en.wikipedia.org/wiki/Penny_Lane)) and the hockey player Sydney Crosby ([wikipedia link](https://en.wikipedia.org/wiki/Sidney_Crosby)).

![penny and sydney](https://s3.amazonaws.com/hosthealth-static-assets/pennysydney.jpeg)

Photo credit goes to my mom.