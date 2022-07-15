EC2 instance: 
 - Instance Metadata Service - provides information about a EC2 instance, but can be used only by the instance
 - User data - scripts instance to configure itself
             - executed only in the first boot
             - limited to 16kb

Instance Store Volumes:
- ephemeral


Amazon Elastic Block Store(EBS):
- data independent from instance
- pay for provisioned storage
- exist in a single AZ


-> VPC -> Subnets -> Internet Gateway -> Route table
