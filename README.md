# Authentication-vs-Authorization

<img width="720" height="405" alt="image" src="https://github.com/user-attachments/assets/5b461888-79bd-4e51-9bcd-ad4f541b7472" />

When you first start learning about cybersecurity, IAM (Identity and Access Management), or any IT domain, two terms often confuse beginners — **Authentication** and **Authorization**. Though they sound similar, they serve very different purposes in the world of cybersecurity.

If you’ve ever tried logging into an account and then got a *‘You don’t have permission’* message, you’ve experienced Authentication and Authorization in action. In this blog, we will break down these two concepts and explore related topics like Identity, Access Control, and Federation, to build a strong foundation.

## What is Authentication?
**Authentication** is the process of verifying who you are.
Think of it as your identity check. Are you really who you claim to be?

**Example**:
When you log in to your AWS account:

>You enter your username and password.

>AWS checks if your credentials match the stored information.

>If it matches, you’re authenticated.

<img width="720" height="720" alt="image" src="https://github.com/user-attachments/assets/f37a71d0-0703-4787-945a-578a364d545e" />

### Common Authentication Methods

There are several authentication methods that different organizations use, these are the most common authentication methods we mostly use in our work places. These authentication methods can be grouped into three main types:

1. Something you know → Username & Password.
2. Something you have → MFA device, Security Tokens, OTP
3. Something you are → Biometric Authentication (Fingerprint, Face recognition)

## What is Authorization?

**Authorization** is the process of verifying what you are allowed to do after you are authenticated. Authorization will always come after you have been authenticated.

Once AWS knows you are “Jane Doe”, **authorization** decides:

1. Can you access the S3 bucket?
2. Can you launch an EC2 instance?
3. Can you delete IAM users?
   
**Example:**
You’ve successfully logged in to AWS (Authentication done). Now, whether you can view an S3 bucket, launch an EC2 instance, or delete an IAM user will depend on the permissions assigned to you through IAM Policies, Roles, and Groups, this is Authorization.
<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/04468067-7786-4575-b56f-5e52447a75fb" />

## Authentication vs Authorization — Comparison

<img width="590" height="248" alt="image" src="https://github.com/user-attachments/assets/b90240be-eace-440e-b461-c7c0546de509" />


## Related Topics

1. **Identity:**
Identity refers to who or what is requesting access.
In AWS, it can be:

Human User (Employees, Admins, Developers)
Application or Service (Lambda function, EC2 instance)

2. **Access Control:**
Once a user is authenticated, Access Control governs/controls what resources the user can access. Common access control models:

* RBAC (Role-Based Access Control): Permissions are assigned to roles, and users inherit those permissions.
* ABAC (Attribute-Based Access Control): Access is granted based on user attributes (department, job title, etc.).
* PBAC (Policy-Based Access Control): Access is governed by defined policies (commonly used in AWS IAM).
   
We will do a deep dive into Access Controls at a later time.

3. **Identity Federation:**
Federation allows users to access resources across multiple systems using a single set of credentials. Example:

Logging into AWS Console using your Google, Okta, or Active Directory credentials.

4. **Single Sign-On (SSO):**
SSO is an authentication method that allows users to access multiple applications with one login. It improves the user experience and reduces password fatigue.

### Why is it important in Cloud Security?
Understanding the difference between authentication and authorization is critical because:

Weak authentication leads to unauthorized access (Identity theft).
Poor authorization can result in over-permissioned users, leading to data breaches when a user’s account is compromised.
Cloud environments like AWS, Azure, and GCP heavily rely on IAM controls, policies, and identity management to ensure secure access.

## Summary

* Authentication = Who you are
* Authorization = What you can do
  
When I first started learning about IAM, I used to mix these terms all the time. But once I understood this flow — ‘First, prove who you are. Then, show what you’re allowed to do’ — it all started making sense. As you continue learning about IAM and Cloud Security, always remember:
**Authentication comes first, but Authorization decides your power.**

If you are interested in learning more about Authentication and Authorization methods, please refer to the resources below:

https://www.ibm.com/think/topics/authentication-vs-authorization

https://www.splunk.com/en_us/blog/learn/authentication-vs-authorization.html





























