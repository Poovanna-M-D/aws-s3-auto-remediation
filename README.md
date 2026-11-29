# AWS S3 Auto-Remediation

A small auto-fix for S3. If anyone in my account weakens a bucket's Block Public Access settings, a Lambda function turns all four settings back on within seconds and emails me what happened.

Built by hand in the AWS Console as the fourth project in my move into AWS cloud security. It builds on [aws-account-security-starter](https://github.com/Poovanna-M-D/aws-account-security-starter) (CloudTrail records the events), [aws-s3-security-starter](https://github.com/Poovanna-M-D/aws-s3-security-starter) (locked-down buckets) and [aws-s3-alerting](https://github.com/Poovanna-M-D/aws-s3-alerting) (the SNS topic I reuse for email).

## Why this matters

In project 3 I was told when a bucket policy changed, but a person still had to react. Turning Block Public Access off is one of the quickest ways to expose a bucket, so this project repairs that change automatically and still tells me about it.

## Architecture

```mermaid
flowchart LR
    A["Someone weakens<br/>Block Public Access<br/>on a bucket"] --> CT["CloudTrail"]
    CT --> EB["EventBridge rule<br/>Put or Delete<br/>PublicAccessBlock"]
    EB --> L["Lambda (Python)<br/>turns all 4 settings on"]
    L --> S3["Bucket fixed"]
    L --> SNS["SNS topic"]
    SNS --> M["Email: what, who,<br/>from where, result"]
    R["IAM role<br/>one S3 action +<br/>publish to one topic"] -.-> L
```

## What I set up

| Piece | Name | Job |
| --- | --- | --- |
| EventBridge rule | `s3-block-public-access-removed-rule` | Matches `PutBucketPublicAccessBlock` and `DeleteBucketPublicAccessBlock` ([pattern](config/event-pattern.json)) |
| Lambda function | `fix-public-access-block` (Python 3.14) | Turns all four settings back on and sends the email ([code](src/fix_public_access_block.py)) |
| SNS topic | `s3-policy-alerts` | Reused from project 3 |
| IAM role | `fix-public-access-block-role` | `AWSLambdaBasicExecutionRole` plus an [inline policy](config/lambda-role-inline-policy.json): one S3 action and one SNS publish |
| Environment variable | `TOPIC_ARN` | The full topic ARN, kept out of the code |

Region used: `ap-southeast-2` (Sydney).

## A design mistake I fixed

My first rule watched only `DeleteBucketPublicAccessBlock`. But unticking "Block all public access" in the S3 console is recorded as `PutBucketPublicAccessBlock` with every value false. Delete comes from API clients (CLI, SDK, Terraform). I caught this before testing and made the rule match both.

That meant my own fix, which is also a Put, would trigger the rule again. The function now ignores failed calls and any Put where all four settings are already on, so it cannot loop.

## How I tested it

I used a throwaway bucket, `poovanna-fix-test1`.

| Test | Event recorded | Result |
| --- | --- | --- |
| Unticked Block all public access in the console | `PutBucketPublicAccessBlock`, all false | Email saying FIXED, setting back On, one email only |
| `aws s3api delete-public-access-block` in CloudShell | `DeleteBucketPublicAccessBlock` | Email saying FIXED, setting back On |

## Screenshots

Account IDs, emails, IP addresses and ARNs are hidden with gray boxes.

- `docs/screenshots/01` to `05`: the role, the function, its environment variable and its code (01 is the error I hit by pasting the topic name instead of the ARN)
- `docs/screenshots/06` to `09`: the rule, first with Delete only, then both operations, and its Lambda target
- `docs/screenshots/10` to `14`: the console test, from creating the bucket to the setting back On
- `docs/screenshots/15` to `17`: the CloudShell test and its email

## What I learned

- The same action looks different in the console and in the CLI, so a rule must match every event name that can cause the change.
- A fix that makes an API call can trigger its own rule. Plan for that before the first test.
- The policy editor and the environment variable both need the full topic ARN, not its name.
- The role can be small when I list exactly which calls the function makes.
- GuardDuty and Security Hub are not available on my account type, so I studied them as concepts. This project is a small hand-made version of "detect, then fix".

## Limitations and next steps

- Covers every bucket in my account, but only in Sydney
- Watches bucket-level Block Public Access only, not account-level settings
- Fixes one kind of change. Public policies, ACLs and objects are not handled
- Next: rebuild the whole thing in Terraform (project 5)

## Cleanup

The test bucket is deleted. The rule, function and role stay running because they cost almost nothing. To remove them: delete the rule, the function and the role. The topic belongs to project 3.

## Docs

- `docs/notes.pdf`: short revision notes for this project
