# OAuth 2.0 Security Lab

A hands-on cybersecurity project exploring OAuth 2.0 authorization flows, security mechanisms, common implementation vulnerabilities, and their mitigations.

## Objectives

- Understand and implement the OAuth 2.0 Authorization Code flow.
- Explore common OAuth security vulnerabilities.
- Reproduce selected vulnerabilities in a controlled local environment.
- Implement security mitigations and verify their effectiveness.

## Planned Architecture

The laboratory will consist of:

1. **Authorization Server:** Handles authentication, authorization requests, authorization codes, and token issuance.
2. **Legitimate Client:** Requests authorization and accesses protected resources.
3. **Malicious Test Client:** Simulates selected OAuth attack scenarios in a controlled environment.
4. **Resource Server:** Hosts protected resources and validates access tokens.

## Technology Stack

- Node.js
- Express.js
- JavaScript
- SQLite
- Burp Suite
- Git and GitHub

## Learning Resources

- [RFC 6749 – OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 7636 – Proof Key for Code Exchange](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 8252 – OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252)
- [RFC 9700 – OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)

## Project Status

Currently in the learning and research phase.

Implementation and security testing will be documented as the project progresses.

## Disclaimer

This project is intended for educational purposes and authorized security testing in controlled environments only.
