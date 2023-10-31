Setup the terraform and also setup the atumatic authentication between aws and terraform using aws cli configuration

# Assignment 1
1. Create the instance as mentioned in the problem statement and it will create with default configs like default vpc, default subnets, etc.


# Assignment 2
1. You can assign elastic ip with different methods;

*    a. Directly using the attribute [associate_public_ip_address = true] in instance block
*    b. Creating dedicated "eip" resource and attaching it with an instance in this block itself.
*    c. Creating general "eip" resource and later linking it with the desired instance.

# Assignment 3
1. You can use multiple provider block with different regions but also have to use alias for each provider with specific region.
2. Or you can use one primary provider and inside each instance block you can implicitly use different provider.

# Assignment 4
You can follow the steps in assignment 5


# Assignment 5
1. create vpc and all its components like subnet, igw(for accessing to internet), route table, route (in route table), security group and provide ingress and egress rules. I was getting error that i was not able to connect to internet from my instance and later found out that i haven't mentioned any egress/outbound rules.
2. Associate subnet with vpc, route table with vpc, sg with vpc, igw with vpc, route table with vpc.
3. Also associate subnet with route table.