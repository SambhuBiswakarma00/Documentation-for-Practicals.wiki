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