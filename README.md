# Docker-Based-Node.js-Application-with-Amazon-DynamoDB-on-AWS-EC2
A step-by-step guide to deploying a containerized Node.js web application on an AWS EC2 instance using Docker, connected to Amazon DynamoDB for storing contact records.


---

## Architecture

### Architecture Diagram
<img width="1280" height="720" alt="dynamodb_node_architecture" src="https://github.com/user-attachments/assets/6746cecf-6d68-4c98-bc10-cb8ecb66d58c" />


---

## AWS Services & Tools Used

| Service / Tool | Purpose |
| :--- | :--- |
| **Amazon DynamoDB** | NoSQL database storing contact items (`Contacts` table) |
| **Amazon EC2** | Linux virtual machine hosting the Docker container |
| **Docker** | Runs the containerized Node.js application (`philippaul/node-dynamodb-demo`) |
| **AWS IAM** | Provides authentication via Access Keys (or EC2 IAM Role) |

---

## Step-by-Step Setup

### 1. Create a DynamoDB Table
1. Open the **Amazon DynamoDB** console.
2. Click **Create table**.
3. Configure:
   - **Table name:** `Contacts`
   - **Partition key:** `id` (Type: **String**)
4. Keep the default settings and click **Create table**.

---

### 2. Launch an EC2 Instance
1. Open the **EC2** console and click **Launch instance**.
2. Choose **Amazon Linux** (e.g., Amazon Linux 2 / 2023).
3. In **Network settings / Security Group**, allow:
   - **SSH (Port 22)** — to connect to the instance
   - **HTTP (Port 80)** — to access the Node.js web app from a browser
4. Launch the instance, select it, and click **Connect** (EC2 Instance Connect or SSH) to open the terminal.

---

### 3. Install Docker & Pull the Image
Run the following commands in the EC2 terminal:

```bash
sudo yum install -y docker
sudo service docker start
sudo usermod -aG docker ec2-user
sudo docker pull philippaul/node-dynamodb-demo
```

---

### 4. Create IAM Access Keys (for Docker Environment Variables)
1. Open the **IAM** console → **Users** → select your IAM user.
2. Go to the **Security credentials** tab → **Access keys** → click **Create access key**.
3. Select the appropriate use case, click **Next**, and create the key.
4. Copy the **Access Key ID** and **Secret Access Key** (ensure the user has DynamoDB permissions, e.g., `AmazonDynamoDBFullAccess`).

> **Security Best Practice:** If you run the Node.js application directly on EC2 (or configure EC2 metadata access for containers), prefer attaching an **IAM Role** with DynamoDB permissions to the EC2 instance instead of passing static access keys.

---

### 5. Run the Docker Container
Start the container with the three required environment variables (`AWS_REGION`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY`), mapping EC2 port `80` to the Node.js app's port `3000`:

```bash
sudo docker run --rm -d \
  -p 80:3000 \
  --name node-dynamo-app \
  -e AWS_REGION=<YOUR_AWS_REGION> \
  -e AWS_ACCESS_KEY_ID=<YOUR_ACCESS_KEY_ID> \
  -e AWS_SECRET_ACCESS_KEY=<YOUR_SECRET_ACCESS_KEY> \
  philippaul/node-dynamodb-demo
```

> Replace `<YOUR_AWS_REGION>` with the region where your DynamoDB table was created (for example, `us-east-1` or `eu-north-1`).

---

## Verification

1. Go to the **EC2** console and copy your instance's **Public IPv4 address**.
2. Open a web browser and navigate to:
   ```text
   http://<EC2_PUBLIC_IP>
   ```
3. Add a contact/user through the web interface.
4. Open the **Amazon DynamoDB** console → **Tables** → `Contacts` → **Explore table items** to confirm the new item was stored.

---

## Optional: Using an IAM Role on EC2
Instead of hardcoding IAM access keys:
1. Go to **IAM** → **Roles** → **Create role**.
2. Select **AWS service** → **EC2**, and attach `AmazonDynamoDBFullAccess` (or a least-privilege DynamoDB policy).
3. Go to your **EC2 Instance** → **Actions** → **Security** → **Modify IAM role**, and attach the role.

---

## Cleanup

To avoid ongoing AWS charges:
1. Stop the container (`sudo docker stop node-dynamo-app`) and terminate the **EC2 instance**.
2. Delete the `Contacts` table in **DynamoDB**.
3. Deactivate/delete the temporary **IAM Access Key** (if created for testing).
