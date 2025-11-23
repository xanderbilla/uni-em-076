# **University Event & Organization Management System**

A modular **microservices-based** platform for managing university **events, clubs, registrations, approvals, ticketing**, and **user profiles**.
Built using **Spring Boot**, **AWS**, and **DynamoDB**, following production-grade architecture principles.

## 🚀 **Tech Stack**

* **Backend:** Spring Boot (Microservices)
* **Auth:** AWS Cognito
* **Database:** DynamoDB
* **File Storage:** Amazon S3
* **Cache / PubSub:** Redis
* **Search:** OpenSearch (optional)
* **Notifications:** SNS / SES / Webhooks

## 🧩 **Microservices**

* **Auth Service** — Cognito-based authentication
* **User Profile Service** — Student, faculty, admin profiles
* **Organization Service** — Schools, departments, clubs, committees
* **Event Service** — Event creation, scheduling, metadata
* **Approval Workflow Service** — Multi-level event approvals
* **Registration Service** — User registrations, waitlist
* **Ticketing Service** — QR-based ticket generation
* **Notification Service** — Email, in-app, SMS notifications
* **Media Service** — Upload & manage event/club images
* **Support Service** — Help & issue tracking (optional)

## 📁 **Architecture**

* Fully **decoupled microservices**
* Event-driven flows using **SQS / SNS**
* Each service maintains its **own DynamoDB table**
* S3 for all media + CloudFront for CDN
* IAM-managed permissions for secure internal service calls

## 📦 **Features**

* University → School → Department → Program → Club hierarchy
* Robust event creation & approval chain
* Registration + waitlist + check-in
* Ticketing with unique QR codes
* Role-based access: Student, Club Manager, School Admin, University Admin
* Auto-calculated academic year based on start year
* Highly scalable DynamoDB-based design

## 📜 **Status**

🟡 **In Development** — core services are being implemented.

## 🤝 **Contributing**

PRs and issue reports are welcome as architecture evolves.

## 📄 **License**

MIT License
