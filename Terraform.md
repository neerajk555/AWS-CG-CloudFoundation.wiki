**Standardize your deployment workflow**

![](https://content.hashicorp.com/api/assets?product=tutorials&version=main&asset=public%2Fimg%2Fterraform%2Fterraform-iac.png)

![image](https://user-images.githubusercontent.com/35992840/217835205-8f552484-aa8c-431f-be41-e2b327403c73.png)

![image](https://user-images.githubusercontent.com/35992840/217835030-464701bd-5994-4b7e-81b4-9012c077d700.png)


**main.tf**

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

provider "aws" {
  region  = "us-west-2"
}

resource "aws_instance" "app_server" {
  ami           = "ami-830c94e3"
  instance_type = "t2.micro"

  tags = {
    Name = "ExampleAppServerInstance"
  }
}
```

 
