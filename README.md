# dynamodb-table-iac

Generate infrastructure code from the JSON output of `aws dynamodb describe-table`
and, optionally, `describe-time-to-live`. The output can be Terraform
(`aws_dynamodb_table`), AWS CDK (`TableV2`), or CloudFormation
(`AWS::DynamoDB::GlobalTable`), including global-table replicas. Zero dependencies.

## Install

```sh
npm install dynamodb-table-iac
```

ESM and CJS, browser-safe, no dependencies.

## Usage

```ts
import {emitTerraform, emitCdk, emitCloudFormation, parseDescribeTableJson} from 'dynamodb-table-iac';

const parsed = parseDescribeTableJson(describeTableOutput); // the CLI's `{"Table": …}` or a bare Table
if (!parsed.ok) throw new Error(parsed.reason);

const input = {table: parsed.table, timeToLive: ttlDescription, region: 'eu-west-1'};

emitTerraform(input);                            // {ok: true, code: 'terraform { … }'}
emitCdk(input);                                  // a complete CDK app on TableV2
emitCloudFormation(input, {syntax: 'yaml'});     // or {syntax: 'json'}
```

Every emitter returns `{ok: true, code}` or `{ok: false, reason}`. The reason
names the unsupported setting and tells you how to fix it in one sentence.

## What is emitted

Key schema and the attribute definitions the emitted keys reference, billing
mode and throughput (table and per-index), global and local secondary indexes,
TTL, deletion protection, streams, SSE (KMS with an AWS-managed key),
table class, on-demand maximum throughput, vector indexes where the target
supports them, and global-table replicas (regions, consistency mode, witness,
per-replica overrides where the target can express them).

## What is not emitted

The header of each generated file lists the omitted settings and what happens
if you apply the configuration to the live table.

- `DescribeTable` omits point-in-time recovery, tags, auto-scaling policies,
  warm throughput, contributor insights, Kinesis streaming destinations, and
  resource policies. The emitter includes a snapshot of the current capacity.
- `DescribeTable` cannot distinguish between AWS-managed and customer-managed
  KMS keys for an SSE-encrypted table. The configuration uses the AWS-managed
  key and includes the live key ARN in a comment.
- The emitter omits deletion protection, PITR, and tags for replicas outside
  the home region because those settings do not synchronize. It omits
  replicas in other accounts and replicas in the `DELETING` state.

## Per-target notes

- **Terraform** puts the definition of each vector index in a `# NOT EMITTED`
  comment because the AWS provider has no DynamoDB vector-index support.
- **AWS CDK** uses `TableV2`, which requires auto-scaled write capacity on a provisioned
  table (min = max = the current WCU is emitted), applies the table's deletion
  protection to every replica, and puts a stream on strong-consistency tables.
  The emitter rejects a strong-consistency region set outside CDK's region groups.
- **CloudFormation** uses `AWS::DynamoDB::GlobalTable` even for a single-region
  table, which has one replica. Its resources match the CDK output.

## Verification

We write the expected outputs in `tests/golden/` by hand. CI runs each one
through its target tool.

- Terraform runs `terraform plan` with hashicorp/aws 6.29 and 6.66 against a
  local `DescribeTable` stub. The check compares planned values with expected
  values derived independently from the raw fixture and runs `terraform fmt -check`.
- The AWS CDK check runs `tsc --strict` and synthesizes each expected output.
  The resulting `AWS::DynamoDB::GlobalTable` must match the CloudFormation golden.
- The CloudFormation check runs `cfn-lint` and parses each YAML golden with
  PyYAML as YAML 1.1 to compare it with the emitter's JSON output. You can run
  `aws cloudformation
  validate-template --template-body file://<golden>` manually. This check
  requires AWS credentials and runs outside CI.

Run them locally with `pnpm validate:terraform --provider 6.66.0` (needs
`terraform`), `pnpm --dir validate/cdk install && pnpm validate:cdk`, and
`cfn-lint --non-zero-exit-code error tests/golden/cloudformation/*`.

## Input contract

Use the PascalCase `DescribeTable` output from the AWS CLI. You can also pass
`DescribeTimeToLive` output and the region where the CLI described the table.
`parseDescribeTableJson` accepts the CLI's `{"Table": …}` envelope or a bare
table. If `TableArn` has an AWS region, the emitter uses it. For a DynamoDB
Local capture (`ddblocal`), it uses the region you pass, if any. The emitter
escapes UTF-8 attribute and index names for each target so a name cannot end a
string or comment in the generated file.
