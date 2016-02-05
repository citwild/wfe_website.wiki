In order to be able to distinguish ACL with different permission levels on different actions like add, delete, update, readonly, etc, the below steps are important:

1. Create a new user group 
      AWS Console -> My Account -> Security Credentials -> Groups -> Create New Group

2. Either attach a pre-defined AWS policy from the wide list of policies or define your own custom policy or policies

3. To define custom policies (Inline Policy) there are two methods. First go to Groups -> Click Group Name -> Inline Policies -> Create Group Policy

   a. Select Policy Generator
        - Select Effect, AWS Service, Action(s) and ARN (Amazon Resource Name)
        example: Allow, Amazon S3, CreateBucket, arn:aws:s3:::<S3_BUCKET_NAME>
        - You can add more Conditions to restrict more parameters as time, location, etc 
        - Add Statement

   b. Select Custom Policy 
       - Select Custom Policy
       - Write your code in Policy Editor
       example: 
       {
        "Version": "2012-10-17",
        "Statement": [
        {
            "Sid": "ListTopLevelBuckets",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketLocation",
                "s3:ListAllMyBuckets"
            ],
            "Resource": "arn:aws:s3:::*"
        },
        {
            "Sid": "ListContentsOfSpecificBucket",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::wferesearchers"
        },
        {
            "Sid": "ManipulateObjectsInBucket",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::wferesearchers/*"
          }
        ]
     }
  - Apply Policy


 

   