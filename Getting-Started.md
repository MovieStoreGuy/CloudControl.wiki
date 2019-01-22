To be able to use this project effectively, we need to set up a few things in order for it to work. Having a ready to go CI would also be of benefit.

## Google Cloud Platform (GCP)
In order to use the GCP component of this project, you will need an (service) account with **owner** applied to it. The reason for this is that this is the only default role that allow for modifying roles of other accounts. 

## Amazon Web Services (AWS)
To be able to use the AWS component of this project, you will need to create an account that has access to the IAM resources. I would recommend following this [intro doc](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html) to get started. You will need the access key and secret key for the account you create.

I would also strongly advocate for the use of federated user access to reduce any manual effort to manage passwords.
  
# Recommend Usage
The best way to use this project would be to create a (private) fork of this project in order to store all the yaml definitions. Alternatively, create a new git repo that only contains the yaml definitions for the given providers and projects.

Once you have decided on the above, ensure you have a team (team of one is also fine) that understands what roles and policies will affect access; this makes sure that no one gives themselves "god mode". The various teams can either come to people that control the project or if they are capable, PR the project themselves. Go through what you (or organisation) believes a review should be; hopefully reading the diff to see what changes are being made. Once it is merged, let the CI do the rest.

# Running in CI
In order to run things in the CI, you will need to obtain some secrets and either store them as secrets within your CI or be able to obtain them within your CI environment. 
Each of the templates define what it requires in order to run so it is best to give them a once over just to double check and get the most up to date information.