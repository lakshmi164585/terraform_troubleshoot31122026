# 1. Terraform – one-line memory notes
Concept	Easy memory explanation
Terraform	Infrastructure as Code (IaC) tool used to create and manage cloud infrastructure.
IaC	Manage infrastructure through configuration files instead of creating everything manually.
Provider	Plugin that allows Terraform to communicate with AWS, Azure, GCP, etc.
Resource	Actual infrastructure component we want to create, such as EC2, S3 or VPC.
Data source	Reads information about existing infrastructure without managing its lifecycle.
Variable	Accepts dynamic input instead of hardcoding values.
Output	Displays useful information after infrastructure deployment.
Module	Reusable collection of Terraform configuration files.
State file	Keeps track of infrastructure Terraform manages and its resource attributes.
Backend	Defines where Terraform state is stored.
State locking	Prevents multiple Terraform operations from modifying the same state simultaneously.
Plan	Shows what Terraform intends to create, update or destroy.
Apply	Executes the proposed infrastructure changes.
Destroy	Deletes infrastructure managed by the Terraform configuration.
Drift	Difference between actual infrastructure and the configuration/state Terraform expects.
Idempotency	Repeatedly applying the same configuration should not create unnecessary changes.
Dependency	Defines which resource must be created before another resource.
Lifecycle	Controls resource behaviour during creation, update and destruction.
# 2. Terraform commands – remember the differences
This is particularly important for interviews.
Command	Purpose	Simple explanation
terraform init	Initialize	Downloads providers and initializes backend.
terraform fmt	Formatting	Automatically formats Terraform files.
terraform validate	Validation	Checks configuration syntax and internal consistency.
terraform plan	Preview	Shows expected infrastructure changes.
terraform apply	Execution	Creates or modifies infrastructure.
terraform show	Inspection	Displays the current state or saved plan.
terraform state list	Listing	Lists resources tracked in state.
terraform state show	Resource details	Shows details of a particular tracked resource.
terraform output	Output values	Displays declared Terraform outputs.
terraform refresh	Refresh	Legacy command to refresh state; prefer a refresh-only plan/apply workflow.
terraform destroy	Cleanup	Destroys managed infrastructure.
terraform providers	Provider details	Shows provider requirements and dependencies.
terraform force-unlock	Unlock	Manually removes a state lock when you have verified no operation is running.
# Most important command differences
1. init vs validate
- init: Prepares the working directory and downloads required providers.
- validate: Checks whether Terraform configuration is structurally valid.
2. validate vs plan
- validate: Checks configuration correctness.
- plan: Checks the proposed changes against the current infrastructure and state; normally requires working provider access.
3. plan vs apply
- plan: Shows what Terraform is going to do.
- apply: Actually performs those changes.
4. apply vs destroy
- apply: Creates or updates infrastructure.
- destroy: Removes managed infrastructure.
3. Terraform state file – very important interview topic
Must know
# What is Terraform state?
Terraform state is a JSON file that maintains the mapping between your Terraform configuration and the real infrastructure created in AWS.

For example:

You wrote this resource:
resource "aws_instance" "my_ec2" {
  ami           = "ami-0960c2f9139091f16"
  instance_type = "t3.micro"

  tags = {
    Name = "Terraform-EC2"
  }
}


After a successful apply, Terraform records details such as:
- Resource type: aws_instance
- Resource name: my_ec2
- AWS instance ID
- AMI ID
- Instance type
- Other tracked attributes
# When does the state file get created?
For your local backend project:
1. You create Terraform configuration files.
2. You run terraform init.
3. You run terraform plan.
4. You run terraform apply.
5. Terraform creates the EC2 instance.
6. Terraform writes the state file, normally named terraform.tfstate.
The state file is generally created when Terraform first needs to persist state, typically during the first successful apply.
Why is the state file important?
Without state, Terraform would not have its normal record of which real-world resources it manages.

# Think of it like this:
- resource.tf = What I want.
- AWS = What actually exists.
- terraform.tfstate = Terraform's record of what it manages.
# What is inside the state file?
It can contain:
- Resource IDs
- Resource attributes
- Provider information
- Resource dependencies
- Outputs and other infrastructure metadata
# Security warning
State files can contain sensitive values, including passwords, tokens or other secrets. Never commit them to a public GitHub repository.
4. What is Terraform state locking?
Imagine two developers are working on the same Terraform project.
- Developer A runs terraform apply.
- Developer B also runs terraform apply.
- Both operations attempt to modify the same infrastructure and state.
This can cause conflicting updates or state corruption.

# State locking prevents concurrent operations from modifying the same state simultaneously.
How does state locking work?
Developer A

Runs terraform apply

Terraform acquires state lock

Other operations must wait or fail.

Terraform updates state

Infrastructure operation completes.

Lock released

Another operation can proceed.


# Why does state locking happen?
- Prevents simultaneous state modifications.
- Avoids conflicting Terraform operations.
- Protects state consistency.
- Reduces the risk of state corruption.
# Where does state locking happen?
It depends on the backend.
Backend	Locking
Local backend	Uses local filesystem locking.
S3 backend	Supports locking with current Terraform S3 backend lockfile configuration.
HCP Terraform	Provides remote state management and locking.
For an S3 backend, a commonly used configuration is:
terraform {
  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}


# The bucket must already exist and the IAM permissions must allow the necessary state and lockfile operations.

Interview answer:

"Terraform state locking prevents multiple users or processes from modifying the same state simultaneously. When one user starts an operation, Terraform acquires a lock. Once the operation completes, it releases the lock. This protects state consistency."
5. Your actual AWS EC2 project – explain it in an interview
keerthi02.hashnode.dev


You successfully provisioned an EC2 instance using Terraform in AWS Mumbai region (ap-south-1).
Project configuration
Item	Your project
Cloud provider	AWS
Region	ap-south-1
Resource	EC2
Instance type	t3.micro
AMI	Amazon Linux 2023
Resource name	aws_instance.my_ec2
Instance tag	Terraform-EC2
Environment	Practice
IaC tool	Terraform
Your Terraform project structure
terraform-project/
│
├── provider.tf
├── resource.tf
├── README.md
├── .gitignore
└── .terraform.lock.hcl


- provider.tf – AWS provider and region configuration.
- resource.tf – EC2 resource definition.
- README.md – Project documentation.
- .gitignore – Prevents unnecessary or sensitive files from being committed.
- .terraform.lock.hcl – Locks provider dependency selections and checksums.
# 6. Your actual troubleshooting experience
This is where you can demonstrate hands-on knowledge rather than just theoretical knowledge.
Error you faced	Root cause	What you learned
terraform valiadate	Command spelling mistake	Correct command is terraform validate.
No changes, 0 resources	Empty Terraform files	Terraform cannot create resources without resource definitions.
Invalid provider configuration	Missing provider block	Configure the AWS provider explicitly.
InvalidClientTokenId	Invalid AWS credentials	Verify credentials and authentication.
AWS command not recognized	AWS CLI not installed or not in PATH	Install/configure AWS CLI if needed.
UnauthorizedOperation	IAM user lacked EC2 permissions	Check IAM policies and required permissions.
GitHub secret scanning blocked push	AWS keys committed in Git history	Remove secrets from files and history, rotate exposed credentials.
Repository not found	Wrong URL or repository not created/accessible	Verify repository URL and access permissions.
# How to explain these issues
Question: Have you faced any Terraform errors?

Answer:

"Yes. During my AWS EC2 provisioning project, I faced provider configuration and AWS authentication issues. Initially, Terraform reported an invalid provider configuration because the AWS provider block was missing. After configuring the provider, I faced an invalid security token error, which indicated an authentication problem. Later, I encountered an UnauthorizedOperation error because the IAM user did not have the required EC2 RunInstances permission. I investigated the errors separately and resolved the configuration and permission issues before successfully provisioning the EC2 instance."

This is a good example of practical troubleshooting.
# 7. What does a 3-year experienced Terraform/AWS DevOps engineer need to know?
An interviewer generally expects more than knowing terraform init, plan and apply.

Here are the areas you should prepare.
Area	What you should be able to explain or demonstrate
Terraform basics	Providers, resources, variables, outputs, data sources
State management	State file, locking, remote backend, state migration
AWS networking	VPC, subnet, route table, IGW, NAT, Security Groups
Compute	EC2, ALB, Auto Scaling
IAM	Roles, policies, least privilege
Reusability	Modules, input variables, outputs
Environments	Dev, QA, staging, production
Provisioning	Create infrastructure using Terraform
CI/CD	Run Terraform through Jenkins or Azure DevOps pipelines
Troubleshooting	Provider errors, IAM errors, dependency errors, drift
Security	Secrets management, encryption, secure state storage
Collaboration	Git, pull requests, code review, remote state
Three-year-level topics to practise next
Level 1 – Foundation
Started

- Terraform init, validate, plan and apply
- AWS provider and EC2 resource
- State file and GitHub
  
  Level 2 – Intermediate
- Variables and outputs
- Data sources
- VPC and Security Groups
- Remote state and state locking
- Terraform modules
  
  Level 3 – Interview-ready practical
- Build reusable AWS infrastructure
- Separate dev and production environments
- Terraform with Jenkins CI/CD
- State migration and drift troubleshooting
- IAM roles and secrets management

# 8. Interview questions – test yourself
Try answering these without looking at the notes.
Terraform mock interview
1 / 7

What is the difference between terraform plan and terraform apply?
Reveal answerPreviousNext question

# 9. How to describe your experience honestly
You have now completed one real AWS EC2 provisioning exercise and troubleshooting workflow. That is a useful foundation, but one practice project alone does not establish three years of production Terraform experience.

# You can say:
"I have hands-on experience working with AWS infrastructure and DevOps activities. I recently worked on an EC2 provisioning project using Terraform, where I configured the AWS provider, defined infrastructure resources, executed Terraform workflows and troubleshot provider authentication and IAM permission issues. I also worked on documenting the project and managing the code using Git and GitHub. I am currently strengthening my Terraform skills in state management, modules and CI/CD automation."

For your overall experience, describe the actual work you have performed at ABL separately from your personal practice projects. Do not claim production Terraform deployments or remote-state administration unless you have actually done them.
My recommended next practical project
Build a complete AWS infrastructure project rather than stopping at EC2.
====================================================
Project 02: Terraform AWS VPC + Public Subnet + Security Group + EC2

That will help you explain:
- How VPC networking works.
- How EC2 gets internet access.
- 
- How Security Groups control traffic.
- How Terraform dependencies work.
- How to use variables and outputs.
- How to organize Terraform files professionally.
This is the next step that will move your preparation from basic Terraform commands towards the practical expectations of an experienced AWS DevOps interview.