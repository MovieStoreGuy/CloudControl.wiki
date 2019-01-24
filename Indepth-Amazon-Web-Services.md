Each cloud provider is slightly different in its needs so in order to facilitate the requirements, it will be documented here as well.

# What requirements do you need?
You will need a _Access Key_ and _Secret Key_ from the credentials file of an account that is able to modify IAM permissions of other accounts. A good guide from AWS regarding initial setup is [here](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html).

Even though it isn't required, I would strongly recommend using federated auth for accounts people will use as this will reduce the manual complexity of managing people's passwords in AWS after the account is created.

# Is there any side affects?
The only side affects that this project could have is overwriting changes made outside of this project.
Any actions taken outside of this project will be repaired by rerunning the apply script.

# How should I set up the CI?
In order to set the CI, you will need to export the following:
```
export AWS_ACCESS_KEY="XXXXXXXXXXXXXXXXXX"
export AWS_SECRET_KEY="XXXXXXXXXXXXXXXXXX"
```

Then you'll need to download and upload the state files if you're not storing them as part of your forked project.