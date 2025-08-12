# How a cloud client lib authenticates

AWS as an example

Very similar in GCP

---

![](./img/secret_id.png)

---

### Accessing AWS S3

```python
import boto3

s3_client = boto3.client(
    's3',
    aws_access_key_id='AKIAIOSFODNN7EXAMPLE',
    aws_secret_access_key='wI/K7MDENG/bPxRfiCYEXAMPLEKEY'
)

# Use the client
response = s3_client.list_buckets()
```

---

![](./img/role.png)

---

![](./img/ec2.png)

---

### The Flow:
1. Attach IAM role to EC2 instance
2. Applications query EC2 metadata service (`169.254.169.254`)
3. Receive temporary STS credentials
4. Use credentials for AWS API calls

---

### Boto3 Integration with EC2 Roles


```python
import boto3

# No credentials needed! Boto3 automatically detects EC2 role
s3_client = boto3.client('s3')
ec2_client = boto3.client('ec2')

# Works seamlessly with assumed role permissions
buckets = s3_client.list_buckets()
instances = ec2_client.describe_instances()
```
---

### Boto3 Credential Chain:
1. **Environment variables** (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY)
2. **Credentials file** (~/.aws/credentials)
3. **EC2 Instance Metadata** ← *This is where EC2 roles come in*
4. **ECS/EKS task roles**
5. **AssumeRole with web identity**

---

### Best Practices:
- Never hard-code credentials when using EC2 roles
- Credentials rotated often 
- Use least-privilege IAM policies
- Monitor CloudTrail for role usage

---

## The End

Questions?
