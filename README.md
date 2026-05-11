# AWS EFS Lab

## Overview
This project demonstrates the creation and configuration of an Amazon Elastic File System (EFS) connected to an EC2 instance using AWS.

The objective of this lab was to practice:
- Amazon EFS
- EC2 integration
- Mount targets
- Linux commands
- Persistent shared storage in AWS

---

## Services Used
- Amazon EC2
- Amazon EFS
- AWS Systems Manager
- Amazon Linux
- Security Groups
- VPC

---

## Steps Performed

### 1. Created an Amazon EFS File System
The EFS file system was created in the AWS Console with encryption enabled.

### 2. Configured Mount Targets
Mount targets were automatically created in multiple Availability Zones.

### 3. Created and Connected an EC2 Instance
An EC2 instance was launched and accessed using AWS Systems Manager Session Manager.

### 4. Installed Amazon EFS Utilities
```bash
sudo yum install -y amazon-efs-utils
```

### 5. Mounted the EFS File System
```bash
sudo mkdir /mnt/efs
sudo mount -t efs fs-0fba13b032ad86da9:/ /mnt/efs
```

### 6. Tested File Creation
```bash
echo "funcionando" > teste.txt
cat teste.txt
```

The file system was mounted successfully and file persistence was confirmed.

---

## Screenshots

### Amazon EFS File System
![EFS File System](images/Captura%20de%20tela%20de%202026-05-11%2009-40-36.png)

### Mount Targets
![Mount Targets](images/Captura%20de%20tela%20de%202026-05-11%2009-42-02.png)

### EC2 Instance
![EC2 Instance](images/Captura%20de%20tela%20de%202026-05-11%2009-43-31.png)

### EFS Mounted on EC2
![EFS Mounted](images/Captura%20de%20tela%20de%202026-05-11%2009-23-15.png)

---

## Result
The Amazon EFS file system was successfully connected to the EC2 instance and tested through file creation and read operations.

---

## Author
Carlos Daniel Silva Morais
