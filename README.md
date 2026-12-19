# AWS Mini Projects

Hands-on AWS cloud & DevOps mini-projects: EC2 + Nginx deployments, S3 static website hosting, IAM, VPC networking, and troubleshooting notes.

## Labs Index

| # | Project | AWS Services | Key Concept Learned |
| :--- | :--- | :--- | :--- |
| 01 | [EC2 + Nginx React/Vite Deployment](./01-ec2-nginx-react-deploy/) | EC2 (`t3.micro`), Security Groups, Key Pairs, EBS | SSH key ACLs, Nginx web root, diagnosing raw JSX vs `dist/` build via logs |
| 02 | [S3 Static Website Hosting (Zero VM)](./02-s3-static-website-hosting/) | S3, Bucket Policy, Static Hosting | Object storage hosting, `s3:GetObject` policy, static UI vs backend API boundary |
| 03 | [Multi-Container Blog + Grafana on EC2](./03-ec2-docker-compose-blog-app/) | EC2 (`t3.medium`, 30 GiB), Security Groups, Docker Compose | Compose on Ubuntu, `VITE_API_URL=/api` Nginx proxy, SG IPv4 vs IPv6 debugging |
