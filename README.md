<div align="center">

# 📧 Smart Gmail Inbox Automation with n8n

### 🚀 From Inbox Overload to Intelligent Workflow Automation

**A real-world automation project that simplifies Gmail inbox
management using n8n, Gmail API, and visual workflows.**

<br>

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-API-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-No_Code-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype-yellow?style=for-the-badge)

<br>

**Build Smarter • Automate Better • Save Time**

</div>

---

## 🌟 Project Overview

What would you do if your Gmail inbox contained
thousands of emails?

My Gmail inbox had accumulated **6,712 emails**.

Instead of manually managing unwanted emails,
I decided to explore workflow automation.

Using **n8n**, I designed a multi-branch Gmail
automation workflow to retrieve messages and
perform automated email cleanup operations.

The project demonstrates how visual automation
tools can simplify repetitive everyday tasks.

### 🎯 The Challenge

- Thousands of accumulated emails
- Excessive promotional messages
- Time-consuming manual cleanup
- Repetitive email-management activities
- Difficulty maintaining an organized inbox

### 💡 The Solution

Build an automated Gmail management workflow
using n8n and Gmail API integration.

The workflow retrieves messages, processes
different email categories, and supports
automated cleanup operations.

---

# 📸 Project Demonstration

## 01 | Before Automation

### 📩 The Problem: 3,451 Promotional Emails

Before implementing the automation, Gmail
displayed **3,451 promotional emails**.

This provided a practical opportunity to
experiment with automated inbox cleanup.

<div align="center">

<br>

<img width="1757" height="922" alt="image png (2)" src="https://github.com/user-attachments/assets/c72e1427-5b48-46c0-b092-0c9a8d9d2d8f" />


<br><br>

**Figure 1: Gmail Promotions Before Automation**

</div>

<br>

---

## 02 | n8n Workflow Automation

### ⚙️ Building the Automated Cleanup Workflow

I designed a multi-branch workflow using
n8n and Gmail integration.

The workflow includes:

- Gmail Trigger
- Spam message retrieval
- Multiple message retrieval
- Category-based message retrieval
- Gmail deletion operations

During testing, the category cleanup branch
processed **100 message items**.

The workflow execution completed successfully.

<div align="center">

<br>

<img width="1604" height="788" alt="image png (1)" src="https://github.com/user-attachments/assets/0382dbf4-3bec-4b7d-baa6-23927e1ee933" />


<br><br>

**Figure 2: n8n Gmail Automation Workflow**

</div>

<br>

---

## 03 | After Automation

### ✅ The Result: 3,351 Promotional Emails

After running the automation, the Gmail
Promotions category displayed **3,351 emails**.

This represents a reduction of 100 messages
compared with the earlier screenshot.

<div align="center">

<br>

<img width="1780" height="905" alt="image png" src="https://github.com/user-attachments/assets/bab85490-a6a3-4e1f-9057-3d74f67af8a9" />


<br><br>

**Figure 3: Gmail Promotions After Automation**

</div>

<br>

---

# 📊 Automation Results

<div align="center">

### 🎯 100 Fewer Promotional Emails

| Performance Metric | Result |
|:-------------------|:------:|
| 📩 Initial Promotional Emails | 3,451 |
| 📬 Final Promotional Emails | 3,351 |
| 🗑️ Observed Reduction | 100 |
| 📉 Percentage Reduction | 2.90% |
| ⚙️ Workflow Execution | Successful |
| 🔄 Category Branch Items | 100 |
| 📥 Message Retrieval | 5 Items |

</div>

### 📈 Key Observation

The Gmail screenshots show a reduction of
100 promotional emails.

The n8n execution screenshot also shows
100 items passing through the category
cleanup branch.

These observations demonstrate measurable
progress in the automation project.

> **Note:** The screenshots show the observed
> email-count reduction and successful workflow
> execution. They do not independently verify
> permanent deletion of every message.

---

# 🛠️ Technology Stack

| Technology | Purpose |
|:-----------|:--------|
| **n8n** | Visual workflow automation |
| **Gmail** | Email management platform |
| **Gmail API** | Email retrieval and deletion |
| **OAuth 2.0** | Secure Gmail authentication |
| **JSON** | Workflow configuration |
| **GitHub** | Project documentation and version control |

---

# ⚙️ Workflow Architecture

The workflow begins with a Gmail Trigger
and connects to three processing branches.

```text
                    Gmail Trigger
                          |
             +------------+------------+
             |            |            |
             v            v            v
        Delete Spam    Get Many     Delete Category
         (Get All)     Messages       (Get All)
             |                         |
             v                         v
         Delete a                  Delete a
          Message                   Message
```

## 🔍 Workflow Components

### 1️⃣ Gmail Trigger

The Gmail Trigger starts the workflow
when the configured Gmail event occurs.

**Responsibilities:**
- Initiate workflow execution
- Detect configured Gmail events
- Send data to connected branches

### 2️⃣ Delete Spam

A Gmail Get Many operation configured
for spam-related message retrieval.

**Responsibilities:**
- Retrieve matching messages
- Provide message data
- Support spam cleanup operations

### 3️⃣ Get Many Messages

Retrieves multiple Gmail messages.

**Responsibilities:**
- Fetch Gmail messages
- Return message information
- Support further processing

### 4️⃣ Delete Category

A Gmail Get Many operation used for
category-based message retrieval.

**Responsibilities:**
- Retrieve selected messages
- Process message batches
- Pass results to deletion operations

### 5️⃣ Delete a Message

A Gmail node configured to perform
message deletion operations.

**Responsibilities:**
- Receive Gmail message IDs
- Execute configured deletion actions
- Support automated inbox cleanup

---

# ✨ Key Features

✅ Gmail integration using n8n

✅ Event-driven workflow triggering

✅ Multi-branch workflow architecture

✅ Gmail message retrieval

✅ Category-based email processing

✅ Configured deletion operations

✅ Successful workflow execution

✅ Processing of 100 message items

✅ Observable reduction in promotional emails

✅ Visual execution monitoring

---

# 🚀 Getting Started

## Prerequisites

Before running this project, ensure you have:

- An n8n instance
- A Gmail account
- Gmail API access
- OAuth 2.0 credentials
- Basic knowledge of n8n workflows

## Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/n8n-gmail-inbox-automation.git
```

```bash
cd n8n-gmail-inbox-automation
```

Replace `YOUR_USERNAME` with your GitHub username.

## Step 2: Open n8n

Open your n8n instance.

Create a new workflow or import
the workflow configuration.

## Step 3: Import the Workflow

Import:

```text
workflows/gmail-automation.json
```

The JSON file should be exported from
the original n8n workflow.

## Step 4: Configure Gmail Authentication

1. Open a Gmail node.
2. Select Gmail OAuth2 credentials.
3. Connect your Google account.
4. Authorize the required permissions.
5. Test the Gmail connection.

## Step 5: Review Workflow Settings

Check the configuration of:

- Gmail Trigger
- Get Many Messages
- Spam retrieval
- Category retrieval
- Delete Message nodes

Ensure the correct message IDs are
passed to deletion operations.

## Step 6: Test the Automation

Start with a small number of test emails.

Verify:

- Trigger execution
- Message retrieval
- Category filters
- Message ID mapping
- Deletion conditions
- Execution results

## Step 7: Activate the Workflow

Activate the workflow only after
confirming that the configured cleanup
operations behave as intended.

> ⚠️ **Warning:** Gmail deletion operations
> can permanently remove messages.
> Always test with non-essential emails.

---

# 📁 Repository Structure

```text
n8n-gmail-inbox-automation/
│
├── README.md
│
├── workflows/
│   └── gmail-automation.json
│
├── screenshots/
│   ├── gmail-before.png
│   ├── n8n-workflow.png
│   └── gmail-after.png
│
└── .gitignore
```

---

# 🧠 What I Learned

Building this project strengthened my
understanding of several automation concepts.

### 🔹 Workflow Design

Learned how to create multi-branch
automation workflows using n8n.

### 🔹 Gmail API Integration

Gained hands-on experience connecting
Gmail with an external automation platform.

### 🔹 Data Flow

Understood how message data moves
between connected workflow nodes.

### 🔹 Automation Testing

Learned how to execute workflows,
inspect results, and identify issues.

### 🔹 Problem Solving

Applied automation concepts to a
real-world productivity challenge.

---

# 🔮 Future Improvements

Planned enhancements include:

- 🤖 AI-powered email classification
- 🏷️ Automatic Gmail labeling
- 📢 Promotional email filtering
- 🛡️ Safer deletion conditions
- ⏰ Scheduled inbox cleanup
- 📊 Automation performance tracking
- 🔔 Error notifications
- 📝 Detailed execution logging
- 🔄 Improved workflow reliability

---

# 🔐 Security & Privacy

This project uses Gmail authentication
and email-management operations.

To maintain security:

- Never commit OAuth tokens.
- Never publish Gmail credentials.
- Remove sensitive information from exports.
- Avoid exposing private email contents.
- Review deletion conditions carefully.
- Test with non-essential messages.

**Recommended:** Use Gmail labels or
archiving before implementing irreversible
deletion operations.

---

# 📌 
The project currently demonstrates:

- Successful Gmail integration
- Working Gmail Trigger
- Message retrieval
- Multi-branch workflow execution
- Processing of 100 category items
- An observed reduction of 100 promotional emails

Further validation and improvements
are planned before production deployment.

---

# 💭 Final Thoughts

> "Automation begins when we stop repeating
> the same tasks and start building smarter
> ways to accomplish them."

This project started with a cluttered
Gmail inbox and a simple question:

**Can I automate this?**

By experimenting with n8n, I turned
that question into a practical
workflow automation project.

The biggest achievement was not just
reducing the number of promotional emails.

It was gaining hands-on experience
designing, testing, and improving
a real automation workflow.

---

<div align="center">

## ⭐ Support This Project

If you find this project useful,
consider giving it a star!

<br>

**Built with ❤️ using n8n and Gmail**

### 🚀 Build • Automate • Learn • Improve

</div>
