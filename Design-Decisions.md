# Why create this project?
I created this project as I originally needed a controlled method of adding and removing people to various Google Cloud Platform projects. There was a few solutions to use but I wanted a single source of truth with version control for IAM access. As the project idea started gain traction, I wanted to expand to different cloud providers to support different needs.

Terraform was a neat way to be able to provide this functionality but it requires a lot of technical knowledge before doing any meaningful work which is non ideal if you want your entire team to be able to use this project. I had worked on a tool called [vortex](https://github.com/AlexsJones/vortex) with the project owner to support meaningful templates that was also simple to run. The benefit of using a custom templator is that we can add support for obtaining secrets from various secret engines or from environment variables.

# What is the point of templating terraform files?
I honestly believe that terraform is not a friendly tool for the non DevOps inclined person. This approach means that anyone within the engineering org can observe what roles they have applied to them and easily PR and additional roles that they need as the time arrises.

# Why not use a terraform backend?
The rationale of not using a terraform backend means that state is stored on disc and then within the CI, the person using it can decide how they want to store the state. Furthermore, there is limitations with backends and buckets on GCP that stopped me originally from going down this path.

# Why not use terraform's ____ feature?
The simple answer is, I probably didn't know it existed. I stand firm by my claim that terraform isn't a friendly tool for those who aren't initiated. This project is about making lives easy for those who have to manage access, not make it more challenging or additional dependancies. 