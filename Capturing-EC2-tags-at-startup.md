Note: This page is only relevant if you run the agent on AWS EC2.

# Goal: capture all EC2 tags at startup
The list of instance tags that can be retrieved using the [local metadata interface](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AESDG-chapter-instancedata.html) excludes custom tags set using the EC2 API.

In order to gather all tags including custom tags, the agent has to query the EC2 API. And to do so it needs credentials to sign all its requests. Rather than forcing credentials to be passed at startup time, AWS IAM allows for temporary credentials to be requested by an instance to then make API calls.