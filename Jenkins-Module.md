# Setting up Jenkins on local system

1. Install java.
2. Configure the JAVA_HOME.
3. Install the Jenkins.





# **Assignment 1**

**Steps :**

1. Use ngrok to expose the local jenkins server over internet.
2. Create github repo and add webhook using this local jenkins server url that we got using ngrok for the webhook payload url.
3. Create Job in jenkins which trigger this job and when the job is triggered then the codes in github repo should be copied in jenkins server.
4. While building this job, i got error "Host key verification error" although i have already configured the ssh authentication between my local machine and github.
5. I resolved this issue by logging into user->jenkins and again setting up ssh authentication between jenkins user and github. And this solved the issue.




# **Assignment 2**

**Steps :**

1. Create two ec2 instances on aws.
2. Installed java on these worker servers( as worker/slave server only needs java to run jenkins jobs).
3. Establish passwordless authentication between jenkins master node and these two slave nodes by copying master's ssh public key to authorize keys in slave nodes.
4. While building the job i was getting error while tying to pull codes from github to worker nodes, resolved this by again setting ssh authentication between worker nodes and github.
5. Job was successful.