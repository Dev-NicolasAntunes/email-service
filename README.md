# Email Service

Java Spring Boot AWS SES REST API

This project is a REST API for sending emails through **Amazon Simple Email Service (AWS SES)**.

The service was developed as a backend project focused on external service integration, clean separation of responsibilities, error handling, and REST API development.

The application receives email requests through an HTTP endpoint and delegates the email delivery to AWS SES through an abstraction layer, keeping the application logic independent from the email provider implementation.

## Table of Contents

* Installation
* Configuration
* Usage
* API Endpoint
* Request Example
* Architecture
* Error Handling
* Technologies

## Installation

Clone the repository:

```bash
git clone https://github.com/Dev-NicolasAntunes/email-service.git
```

Navigate to the project directory:

```bash
cd email-service
```

Run the application with Maven:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

## Configuration

The service uses **AWS SES** to deliver emails.

AWS credentials must be configured through the AWS SDK's standard credential provider chain before running the application.

For example, AWS credentials can be configured through the AWS CLI:

```bash
aws configure
```

The application uses the AWS region configured in the environment/AWS SDK configuration.

> Make sure the sender email address is verified in Amazon SES. Depending on the AWS SES account status, recipient email addresses may also need to be verified.

## Usage

The API runs on:

```text
http://localhost:8080
```

The email endpoint is:

```text
POST /api/email
```

The service accepts the recipient, subject, and body of the email and sends the message through Amazon SES.

## API Endpoint

### Send Email

```text
POST /api/email
```

Request body:

```json
{
  "to": "recipient@example.com",
  "subject": "Test Email",
  "body": "This is a test email sent through the Email Service."
}
```

Successful response:

```text
200 OK
Email sent successfully
```

If an error occurs while communicating with AWS SES:

```text
500 Internal Server Error
Error while sending email
```

## Architecture

The project follows a layered architecture with an abstraction between the application logic and the external email provider.

### Controller

`EmailSenderController`

Responsible for exposing the REST endpoint and receiving email requests from clients.

### Application Layer

`EmailSenderService`

Contains the application-level email sending logic and delegates the operation to the email sender gateway.

### Core

`EmailRequest`

Represents the data required to send an email:

* Recipient
* Subject
* Body

`EmailSanderUseCase`

Defines the use case responsible for sending emails.

### Adapter

`EmailSenderGateway`

Defines the contract used by the application to send emails without being directly coupled to a specific email provider.

### Infrastructure

`SesEmailSender`

Implements the email gateway using **Amazon SES**.

`AwsSesConfig`

Responsible for configuring the AWS SES client used by the application.

This separation makes it possible to replace AWS SES with another email provider without changing the application layer.

## Error Handling

The service implements custom exception handling for failures during email delivery.

AWS SES service exceptions are converted into a domain-specific:

```text
EmailServiceException
```

This prevents infrastructure-specific exceptions from leaking directly into the application layer.

## Technologies

* Java 17
* Spring Boot
* Spring Web
* AWS SDK for Java
* Amazon Simple Email Service (SES)
* Maven
* Lombok
* JUnit 5

## Testing

The project includes Spring Boot integration testing to verify that the application context loads successfully.

Run the tests with:

```bash
./mvnw test
```

On Windows:

```bash
mvnw.cmd test
```
