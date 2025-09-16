## Create new profile

```
aws configure --profile [name_of_profile_you_want_to_setup]
```

## Check all configuration on system

```
aws configure list-profiles
```

## Detail of configuration

### Default

```
aws configure list
```

### Profile Specific

```
aws configure list --profile [name_of_profile_you_want_to_setup]
```

## Copy files from local to the bucket

### Default

```
aws s3 cp local-directory-path s3://<bucket-name>/ --recursive
```

### Profile Specific

```
aws s3 cp local-directory-path s3://<bucket-name>/ --recursive --profile profile-name
```

## List bucket

### Default

```
aws s3 ls
```

### Profile Specific

```
aws s3 ls --profile teltex
```

## Sync source bucket to destination bucket

```
aws s3 sync s3://[source_bucket] s3://[destination_bucket]
```
