# AWS S3 Static Portfolio Website using Terraform

## Project Overview

This project demonstrates how to host a static portfolio website on Amazon S3 and manage the infrastructure using Terraform.

## Technologies Used

- Amazon S3
- Terraform
- AWS CLI
- HTML
- Git and GitHub

## Architecture

1. Terraform connects to AWS using a configured AWS CLI profile.
2. Terraform manages the S3 bucket.
3. Static website hosting is enabled.
4. A bucket policy allows public read access to website objects.
5. Terraform uploads the index.html file.
6. Visitors access the portfolio through the S3 website endpoint.

## Project Structure

~~~text
S3-Portfolio-Terraform/
├── main.tf
├── index.html
├── README.md
├── .gitignore
└── .terraform.lock.hcl
~~~

## Terraform Commands

Initialize:

~~~bash
terraform init
~~~

Format:

~~~bash
terraform fmt
~~~

Validate:

~~~bash
terraform validate
~~~

Preview changes:

~~~bash
terraform plan
~~~

Apply approved changes:

~~~bash
terraform apply
~~~

## Live Website

http://ayush-mehunkar-portfolio.s3-website.ap-south-1.amazonaws.com

## Security Notes

- Terraform state files are excluded from Git.
- AWS credentials are not stored in this repository.
- Public access is limited to reading website objects.
- force_destroy is disabled.

## Learning Outcomes

- Infrastructure as Code (IaC).
- AWS S3 bucket management.
- Static website hosting.
- Terraform state import.
- Git and GitHub version control.
