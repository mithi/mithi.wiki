Create github account 
create new ssh keys
```
$ ssh-keygen -t ed25519 -C "your_email@example.com"
```

Then add the newly generated file
```
 ssh-add -K ~/.ssh/id_ed25519
```

https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

Then
1. Install the following
- Docker version 20.10.5, build 55c4c88

Because I only have 34 GB out of 128 GB left on my Macbook pro Mid-2014
I had to apply and restart my resources:

preferences > resources > advanced
```
CPUs: 2
Memory: 2.00 GB
Swap: 1GB
Disk Image Size = 8 GB
```

2. Install aws-cli
 aws-cli/2.1.37 Python/3.8.8 Darwin/19.6.0 exe/x86_64 prompt/of

3. configure aws-cli
```
$ aws configure
AWS Access Key ID [None]: YOUR_ACCESS_KEY_ID
AWS Secret Access Key [None]: YOUR_SECRET_ACCESS_KEY
Default region name [None]: ap-southeast-2
Default output format [None]:
```

You can check if its properly configured

```
view ~/.aws/config
# Should contain region = ap-southeast-2z
view ~/.aws/credentials
# Should contain aws_access_key_id and aws_secret_access_key
```

4. I had to do the following:

```
aws ecr get-login-password \
    --region ap-southeast-2 \
| docker login \
    --username AWS \
    --password-stdin <aws_account_id>.dkr.ecr.ap-southeast-2.amazonaws.com
```

Because this is depecrated on aws/cli/2.1.36
```
aws ecr get-login --region ap-southeast-2 --no-include-email
```
See also:
https://docs.aws.amazon.com/cli/latest/reference/ecr/get-login.html
https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ecr/get-login-password.html

4. Then I was successful at pulling everything...
```
$ docker-compose pull
```