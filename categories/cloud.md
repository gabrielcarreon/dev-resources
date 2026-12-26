# Cloud

AWS and cloud architecture tooling, infrastructure as code, containers, and security and cost checks.

## AWS

| Repository | What it is and why it's useful |
| --- | --- |
| [aws/aws-cli](https://github.com/aws/aws-cli) | The official command-line interface for Amazon Web Services. Everyday tool for inspecting and managing AWS resources. |
| [aws/aws-cdk](https://github.com/aws/aws-cdk) | Defines cloud infrastructure in familiar programming languages and synthesizes CloudFormation. A good fit when infrastructure should live next to application code. |
| [boto/boto3](https://github.com/boto/boto3) | The AWS SDK for Python. Use it to call AWS services from scripts, Lambdas, and Python backends. |
| [aws/aws-sam-cli](https://github.com/aws/aws-sam-cli) | CLI to build, test, debug, and deploy serverless applications defined with AWS SAM. Useful for local Lambda workflows. |

## Infrastructure as code

| Repository | What it is and why it's useful |
| --- | --- |
| [hashicorp/terraform](https://github.com/hashicorp/terraform) | Declarative infrastructure as code across cloud providers. Widely used for provisioning and reviewing cloud changes. |
| [opentofu/opentofu](https://github.com/opentofu/opentofu) | An open-source infrastructure-as-code tool for declaratively managing cloud infrastructure. The community fork to consider alongside Terraform. |
| [pulumi/pulumi](https://github.com/pulumi/pulumi) | Infrastructure as code in general-purpose programming languages. Useful when you want loops, types, and shared libraries instead of a separate config language. |

## Containers, security, and cost

| Repository | What it is and why it's useful |
| --- | --- |
| [docker/compose](https://github.com/docker/compose) | Defines and runs multi-container applications with Docker. The standard way to run local app, database, and cache stacks together. |
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | Finds vulnerabilities, misconfigurations, secrets, and SBOMs in containers, Kubernetes, repositories, and clouds. A practical security scan for images and IaC. |
| [infracost/infracost](https://github.com/infracost/infracost) | Cloud cost estimates for infrastructure as code, aimed at engineers and CI. Helps catch expensive Terraform or OpenTofu changes before they are applied. |
