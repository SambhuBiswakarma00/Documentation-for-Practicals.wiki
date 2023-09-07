**Setting up Jenkins on local system**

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
4. Created the jobs which were restricted to run on provided node/server.
5. While building the job i was getting error while tying to pull codes from github to worker nodes, resolved this by again setting ssh authentication between worker nodes and github.
6. Job was successful.




# **Assignment 3**

**Steps :**

1. Create ec2 instances, installed java on them and set the passwordless authentication btw master and worker nodes. Also setup authentication btw workers and github.
2. Create test job with git push as trigger restrict it to run on worker node1/test node.
3. Created github webhook using the ngrok for generating payload url for webhook.
4. Once the test job was successful. Create prod job which was triggered once the test job was build successfully.Set it to run on prod node.



# **Case Study**

**Steps :**

1. Create master and develop branch.
2. Create a build job which will be trigerred by github webhook once commit is made to develop branch. Use ngrok url for local jenkins server for payload url for webhook.
3. Create buil and publish job which will be trigerred by the gihub webhook when commit is made on master branch. Use ngrok url for webhook payload url.
