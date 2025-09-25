# Udacity Project - Deploying a Web Server in Azure

## Overview
This project demonstrates how to deploy a web server environment in Microsoft Azure using **Packer** and **Terraform**.  
A custom Packer image was built and then used with Terraform templates to provision the infrastructure.  
Azure Policy was applied to enforce compliance (for example, requiring tags on resources).

---

## Project Structure
- **main.tf**: Defines the infrastructure resources (Resource Group, Virtual Network, Subnet, Network Security Group, Network Interfaces, and Virtual Machines).  
- **vars.tf**: Contains the input variables such as `location`, `project_name`, and `vm_count`.  
- **outputs.tf**: Displays outputs such as the private IP addresses of the VMs.  
- **web.pkr.hcl**: Packer configuration file to build a custom VM image.  
- **variables.pkrvars.hcl**: (Optional) Holds variables used with Packer.  
- **README.md**: This documentation file.  
- **Evidence**: Screenshots (Azure Policy screenshot + Hello Packer screenshot).

---

## Steps Completed
1. **Packer Image Creation**  
   - Used `web.pkr.hcl` to build a custom Ubuntu image.  
   - Verified the image using:
     ```bash
     packer build web.pkr.hcl
     ```

2. **Infrastructure Deployment with Terraform**  
   - Defined variables in `vars.tf`.  
   - Executed:
     ```bash
     terraform init
     terraform plan
     terraform apply
     ```

3. **Azure Policy Enforcement**  
   - Enabled the *Require Tags on Resources* policy.  
   - Added a tag: `project = mypackerproject`.

4. **Validation**  
   - Virtual machines were successfully deployed.  
   - Accessed the web page showing **Hello Packer**.  
   - Screenshots were taken for the policy and the web page as evidence.

---

## Requirements
- Active Azure subscription.  
- Packer installed locally.  
- Terraform installed locally.  
- SSH key pair for VM login.

---

## Evidence
The following screenshots are attached as separate files (not embedded in this document):
- Screenshot of the **Azure Policy** applied.  
- Screenshot of the **Hello Packer** web page.




3. Run Terraform commands (`init`, `plan`, `apply`) to create the infrastructure.  
4. Verify the deployment in the Azure portal and access the VM web page.  
# azuru1
