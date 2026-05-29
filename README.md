# HashiCorp Certified: Terraform Associate (Terraform Associate) Free Sample Questions

Prepare for the **HashiCorp Certified: Terraform Associate** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/hashicorp/terraform-associate/).*

## Sample Questions

### Question 1

You have some Terraform code and a variable definitions file named dev.auto.tfvars that you tested successfully in the dev environment. You want to deploy the same code in the staging environment with a separate variable definition file and a separate state file.

Which two actions should you perform? (Choose two.)

- A) Copy the existing terraform.tfstate file and save it as staging.terraform.tfstate
- B) Write a new staging.auto.tfvars variable definition file and run Terraform with the var-file=”staging.auto.tfvars” flag
- C) Create a new Terraform workspace for staging
- D) Create a new Terraform provider for staging
- E) Add new Terraform code (*.tf files) for staging in the same directory

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Write a new staging.auto.tfvars variable definition file and run Terraform with the var-file=”staging.auto.tfvars” flag and C) Create a new Terraform workspace for staging**
</details>

---

### Question 2

You add a new provider to your configuration and immediately run terraform apply in the CLI using the local backend. Why does the apply fail?

- A) Terraform needs you to format your code according to best practices first
- B) Terraform requires you to manually run terraform plan first
- C) The Terraform CLI needs you to log into Terraform Cloud first
- D) Terraform needs to install the necessary plugins first

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Terraform needs to install the necessary plugins first**
</details>

---

### Question 3

Which of the following is not an action performed by terraform init?

- A) Create template configuration files
- B) Initialize a configured backend
- C) Retrieve the source code for all referenced modules
- D) Load required provider plugins

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Create template configuration files**
</details>

---

### Question 4

Your DevOps team is currently using the local backend for your Terraform configuration. You would like to move to a remote backend to begin storing the state file in a central location.
Which of the following backends would not work?

- A) Amazon S3
- B) Artifactory
- C) Git
- D) Terraform Cloud

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Git**
</details>

---

### Question 5

When does Sentinel enforce policy logic during a Terraform Cloud run?

- A) Before the plan phase
- B) During the plan phase
- C) Before the apply phase
- D) After the apply phase

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Before the apply phase**
</details>

---

### Question 6

A senior admin accidentally deleted some of your cloud instances. What does Terraform do when you run terraform apply?

- A) Build a completely brand new set of infrastructure
- B) Tear down the entire workspace infrastructure and rebuild it
- C) Rebuild only the instances that were deleted
- D) Stop and generate an error message about the missing instances

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Rebuild only the instances that were deleted**
</details>

---

### Question 7

Which of the following is the correct way to pass the value in the variable num_servers into a module with the input servers in HCL2?

- A) servers - var.num_servers
- B) servers - num_servers
- C) servers - var(num_servers)
- D) $(var.num_servers)

<details>
<summary>Click to reveal answer</summary>

**Answer: A) servers - var.num_servers**
</details>

---

### Question 8

Terraform can import modules from a number of sources `" which of the following is not a valid source?

- A) FTP server
- B) GitHub repository
- C) Local path
- D) Terraform Module Registry

<details>
<summary>Click to reveal answer</summary>

**Answer: A) FTP server**
</details>

---

### Question 9

When should you use the force-unlock command?

- A) You see a status message that you cannot acquire the lock
- B) You have a high priority change
- C) Automatic unlocking failed
- D) You apply failed due to a state lock

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Automatic unlocking failed**
</details>

---

### Question 10

A Terraform provider is not responsible for:

- A) Understanding API interactions with some service
- B) Provisioning infrastructure in multiple clouds
- C) Exposing resources and data sources based on an API
- D) Managing actions to take based on resource differences

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Managing actions to take based on resource differences**
</details>

---

### Question 11

A developer accidentally launched a VM (virtual machine) outside of the Terraform workflow and ended up with two servers with the same name. They don’t know which VM Terraform manages but do have a list of all active VM IDs.

Which of the following methods could you use to discover which instance Terraform manages?

- A) Run terraform taint/code on all the VMs to recreate them
- B) Update the code to include outputs for the ID of all VMs, then run terraform plan to view the outputs
- C) Run terraform state list to find the names of all VMs, then run terraform state show for each of them to find which VM ID Terraform manages
- D) Use terraform refresh/code to find out which IDs are already part of state

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Run terraform state list to find the names of all VMs, then run terraform state show for each of them to find which VM ID Terraform manages**
</details>

---

### Question 12

You have deployed a new webapp with a public IP address on a cloud provider. However, you did not create any outputs for your code.
What is the best method to quickly find the IP address of the resource you deployed?

- A) Run terraform output ip_address to view the result
- B) In a new folder, use the terraform_remote_state data source to load in the state file, then write an output for each resource that you find the state file
- C) Run terraform state list to find the name of the resource, then terraform state show to find the attributes including public IP address
- D) Run terraform destroy then terraform apply and look for the IP address in stdout

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Run terraform state list to find the name of the resource, then terraform state show to find the attributes including public IP address**
</details>

---

### Question 13

How is terraform import run?

- A) As a part of terraform init
- B) As a part of terraform plan
- C) As a part of terraform refresh
- D) By an explicit call
- E) All of the above

<details>
<summary>Click to reveal answer</summary>

**Answer: D) By an explicit call**
</details>

---

### Question 14

Module variable assignments are inherited from the parent module and do not need to be explicitly set.

- A) True
- B) False

<details>
<summary>Click to reveal answer</summary>

**Answer: B) False**
</details>

---

### Question 15

You add a new resource to an existing Terraform configuration, but do not update the version constraint in the configuration. The existing and new resources use the same provider. The working directory contains a .terraform-lock.hcl file.

How will Terraform choose which version of the provider to use?

- A) Terraform will use the latest version of the provider for the new resource and the version recorded in the lock file to manage existing resources
- B) Terraform will use the version recorded in your lock file
- C) Terraform will check your state file to determine the provider version to use
- D) Terraform will use the latest version of the provider available at the time you provision your new resource

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Terraform will use the version recorded in your lock file**
</details>

---

### Question 16

Which of these is not a benefit of remote state?

- A) Keeping unencrypted sensitive information off disk
- B) Easily share reusable code modules
- C) Working in a team
- D) Delegate output to other teams

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Easily share reusable code modules**
</details>

---

### Question 17

The terraform.tfstate file always matches your currently built infrastructure.

- A) True
- B) False

<details>
<summary>Click to reveal answer</summary>

**Answer: B) False**
</details>

---

### Question 18

What features stops multiple users from operating on the Terraform state at the same time?

- A) Provider constraints
- B) Remote backends
- C) State locking
- D) Version control

<details>
<summary>Click to reveal answer</summary>

**Answer: C) State locking**
</details>

---

### Question 19

Which type of block fetches or computes information for use elsewhere in a Terraform configuration?

- A) provider
- B) resource
- C) local
- D) data

<details>
<summary>Click to reveal answer</summary>

**Answer: D) data**
</details>

---

### Question 20

Which backend does the Terraform CLI use by default?

- A) Terraform Cloud
- B) Consul
- C) Remote
- D) Local

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Local**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch Terraform Associate Practice Simulator**](https://mockingowl.com/exams/hashicorp/terraform-associate/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full Terraform Associate Exam**](https://mockingowl.com/exams/hashicorp/terraform-associate/)

---

*Terraform Associate practice test, HashiCorp Terraform certification, Terraform Associate exam, Terraform certification cost, Terraform Associate 004, Infrastructure as Code certification*
