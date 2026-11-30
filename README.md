# AWS EC2: Understand and Build Own EC2 Instance

**Module:** AWS EC2 – Elastic Compute Cloud  
**Date Completed:** November 2026  
**Author:** [Manjiri Sonawane] — [github.com/manjiri-sonawane](https://github.com/manjiri-sonawane)

---

## What This Project Does

In this hands-on session, I learned about AWS EC2 and how to create my own virtual server in the AWS cloud.

I explored EC2 instance configuration, selected an Amazon Machine Image (AMI), chose an instance type, configured security settings, and learned how to connect to the instance.

## Architecture / How It Works

             AWS Cloud
                |
             Amazon EC2
                |
         Select AMI (OS)
                |
         Choose Instance Type
                |
       Configure Key Pair
                |
       Configure Security Group
                |
          Launch Instance
                |
        Connect to EC2 Instance


## Services & Tools Used

- **AWS:** Amazon EC2
- **OS:** Amazon Linux / Ubuntu (based on the AMI selected)
- **Networking:** Security Groups
- **Other:** AWS Management Console, SSH (if used)

## Steps to Reproduce

1. Sign in to the AWS Management Console.
2. Search for EC2 and open the EC2 Dashboard.
3. Click **Launch Instance**.
4. Enter an instance name.
5. Select an Amazon Machine Image (AMI).
6. Choose an instance type.
7. Create or select a key pair.
8. Configure the security group and required inbound rules.
9. Review the configuration and launch the instance.
10. Verify that the instance is running.
11. Connect to the instance using EC2 Instance Connect or SSH.

## Screenshot / Proof of Work

<img width="1437" height="773" alt="Screenshot 2026-11-30 at 11 38 30 AM" src="https://github.com/user-attachments/assets/33af127b-bfdd-49d8-b89e-a246f6e0644a" />
<img width="784" height="484" alt="Screenshot 2026-11-30 at 11 38 52 AM" src="https://github.com/user-attachments/assets/2662be15-1ee9-41e8-99fb-626ccc1a23a9" />
<img width="1430" height="801" alt="Screenshot 2026-11-30 at 11 44 57 AM" src="https://github.com/user-attachments/assets/3be2286f-945f-421c-b3a2-f677f2b8b50b" />

## What I Learned

- Understood what Amazon EC2 is and why it is used.
- Learned how to select an AMI and instance type.
- Practised launching my own EC2 instance.
- Understood the purpose of key pairs and security groups.
- Learned how to connect to a running EC2 instance.

## Common Mistakes to Avoid

- Always select the correct AWS region.
- Choose an instance type according to our requirements.
- Never share your private key (.pem file).
- Avoid opening unnecessary ports in security groups.
- Stop or terminate unused EC2 instances to avoid unexpected charges.

---

*Built as part of my AWS and DevOps learning journey at [ClouderWay Academy](https://clouderway.com).*
