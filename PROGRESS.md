# Project Progress

## Table of Contents

- [Project Overview](#project-overview)
- [Learning status](#learning-status)
  - [RFC 6749 – OAuth 2.0 Framework](#1--rfc-6749--oauth-20-framework)
    - [Section 1: Introduction](#section-1-introduction)
      - [Key concepts understood](#key-concepts-understood)
        - [Roles](#1-roles)
        - [Resource Owner](#resource-owner)
        - [Client](#client)
        - [Authorization Server](#authorization-server)
        - [Resource Server](#resource-server)
        - [Authorization Grant](#2-authorization-grant)
          - [Grant types](#grant-types)
            - [Authorization Code](#authorization-code)
            - [Implicit](#implicit)
            - [Resource Owner Password Credentials](#resource-owner-password-credentials)
            - [Client Credentials](#client-credentials)
        - [Access Token](#3-access-token)
          - [Protocol flow](#protocol-flow)
        - [Refresh Token](#4-refresh-token)
          - [Protocol Flow with the Refresh token](#protocol-flow-with-the-refresh-token)
      - [Important questions / doubts](#important-questions--doubts)
    - [Section 2: Client Registration](#section-2-client-registration)
      - [Key concepts understood](#key-concepts-understood-1)
        - [Client Registration](#1-client-registration)
          - [Type of methods of registration](#type-of-methods-of-registration)
            - [Direct Registration](#direct-registration)
            - [Self Issued Assertion](#self-issued-assertion)
            - [Third Party Issued Assertion](#third-party-issued-assertion)
            - [Trusted channel](#trusted-channel)
         - [Client type](#2-client-type)
            - [Confidential client](#confidential-client)
            - [Public client](#public-client)
         - [Client Identifiers](#3-client-identifiers)
         - [Client authentication](#4-client-authentication)
         - [Client Password](#5-client-password)
         - [Other authentication method](#other-authentication-method)
      - [Important questions / doubts](#important-questions--doubts-1)
    - [Section 3: Protocol Endpoints](#section-3-protocol-endpoints)
      - [Key concepts understood](#key-concepts-understood-2)
      - [Important questions / doubts](#important-questions--doubts-2)
    - [Section 4: Authorization Grants](#section-4-authorization-grants)
      - [Key concepts understood](#key-concepts-understood-3)
      - [Important questions / doubts](#important-questions--doubts-3)
    - [Section 5: Issuing an Access Token](#section-5-issuing-an-access-token)
      - [Key concepts understood](#key-concepts-understood-4)
      - [Important questions / doubts](#important-questions--doubts-4)
    - [Section 6: Refreshing an Access Token](#section-6-refreshing-an-access-token)
      - [Key concepts understood](#key-concepts-understood-5)
      - [Important questions / doubts](#important-questions--doubts-5)
    - [Section 10: Security Considerations](#section-10-security-considerations)
      - [Key concepts understood](#key-concepts-understood-6)
      - [Important questions / doubts](#important-questions--doubts-6)

## Project Overview

. Project: OAuth 2.0 Security Lab

. Repository: https://github.com/BULL-DOZER-1/oauth2-security-lab

. Started: 23 December 2026

. last updated: 25/12/26 00:47 PM 

. Current Phase: Learning

. Completed Phases: None


## Learning status

### 1.  RFC 6749 – OAuth 2.0 Framework


Status:- In progress 

Currently studying: Section 3: Protocol Endpoints

Completed Sections: Section 1: introduction / Section 2: Client registration

Study Plan:

#### _Section 1: Introduction._
- --


**STATUS**: Comeplete


 **Date of completion:**

24/12/26 01:08 AM
 
##### Key concepts understood:
 
###### 1. Roles
- ###### Resource Owner:
The entity capable of granting access to a protected resource to a client requesting the resource. When the resource owner is a person, it is referred to as an end-user 
- ###### Client:
the application that requests and access the protected resource on behalf of the resource owner after the getting the authorization grant from the resource owner
- ###### Authorization Server:
The server that the authorizes the client the client to access the protected after authenticating the resource owner and validating the authorization. 
- ###### Resource Server:
The server that hosts the protected resource and is capable of the accepting and validating access token.

###### 2. Authorization Grant
credentials granted by the resource owner to the client to obtain access token

##### Grant types:
- ###### Authorization Code:
  a credential obtained by the client from authorization server after the resource user authorizes    the client to access the resource 
- ###### Implicit:
  A simple built in browser app without a backend server directly gets the access token in the        resource owner's user agent to access the resource 
- ###### Resource Owner Password Credentials:
  the client can use the resource owner's username and password directly as a authorization grant     to get the access token 
- ###### Client Credentials:
  A server to server login(no end-user involved), the client(server) requests the authorization       server for the access token using its own credentials and secret as authorization grant

###### 3. Access Token:
A key obtained by the handing in the authorization grant to access the protected resource in the    server
##### Protocol flow:

 (A)  The client requests authorization from the resource owner.  The
        authorization request can be made directly to the resource owner
        (as shown), or preferably indirectly via the authorization
        server as an intermediary.
        

   (B)  The client receives an authorization grant, which is a
        credential representing the resource owner's authorization,
        expressed using one of four grant types defined in this
        specification or using an extension grant type.  The
        authorization grant type depends on the method used by the
        client to request authorization and the types supported by the
        authorization server.
        

   (C)  The client requests an access token by authenticating with the
        authorization server and presenting the authorization grant.
        

   (D)  The authorization server authenticates the client and validates
        the authorization grant, and if valid, issues an access token.
        

   (E)  The client requests the protected resource from the resource
        server and authenticates by presenting the access token.
        

   (F)  The resource server validates the access token, and if valid,
        serves the request.
        

###### 4. Refresh Token:
a token obtained by the client along side auth grant, used the get a new grant with less or equal scope when the current grant expires or become invalid 

##### Protocol Flow with the Refresh token

   (A)  The client requests an access token by authenticating with the
        authorization server and presenting an authorization grant.

   (B)  The authorization server authenticates the client and validates
        the authorization grant, and if valid, issues an access token
        and a refresh token.

   (C)  The client makes a protected resource request to the resource
        server by presenting the access token.

   (D)  The resource server validates the access token, and if valid,
        serves the request.

   (E)  Steps (C) and (D) repeat until the access token expires.  If the
        client knows the access token expired, it skips to step (G);
        otherwise, it makes another protected resource request.

   (F)  Since the access token is invalid, the resource server returns
        an invalid token error.

   (G)  The client requests a new access token by authenticating with
        the authorization server and presenting the refresh token.  The
        client authentication requirements are based on the client type
        and on the authorization server policies.

   (H)  The authorization server authenticates the client and validates
        the refresh token, and if valid, issues a new access token (and,
        optionally, a new refresh token).
        
##### Important questions / doubts: 

NO DOUBTS

---
#### _Section 2: Client Registration_
---


**STATUS:** Completed


**Date of completion:** 

24/12/26 4:42pm 
##### Key concepts understood:
###### 1. Client Registration:
Before the any access token is issued a client must registers with the authorization server, to register client ,must specify the client type it is, list of client redirect URIs and other info required like application name, website, description, logo image, the
acceptance of legal terms.

##### Type of methods of registration
- ###### Direct Registration:
  the client developer fills a HTML form on the authorization form to give the necessary details      required by the authorization server 
- ###### Self Issued Assertion:
  The client sends a self signed certificate with all the necessary details to register with the      authorization server, Possible only is the client is trusted and well known.
- ###### Third Party Issued Assertion:
  If the authorization server don't know or trust the client the client can get a trusted third       party to the sign the certificate for it to get registered.
- ###### Trusted channel:
  The authorization server looks for the client details in a trusted channel to get it registered.

###### 2. Client type:
Client type is the way to define a client based on its ability to authenticate securely with the authorization server. Client type is based on the authorization server definition of secure authentication and the level of exposure of the client credentials the authorization server assigns grant type according to the client type of the client. There is primarily 2 client types

- ###### Confidential client:
Client capable of maintaining the confidentiality of their credentials, usually clients implemented on a secure backend server with restrictive access to client credentials, or capable of secure client authentication with other means

- ###### Public client:
Client incapable of maintaining the confidentiality of their credentials, mainly apps running natively on the device or web application executing inside the browser, They don't have a backend server to secure client credentials securely.

###### 3. Client Identifiers:
the authorization server assigns the registered the client with a client identifiers which is basically a string containing registration info of the client. It can't be used for client authentication as its publicly exposed 

###### 4. Client authentication:
A way to identify and make sure the client making the request is the same as the one registered with authorization server.
if the client is a confidential client then the authorization server and client establish a authentication method suitable for the required security measure. Typically client are issued  credentials (passwords/pins/passkeys) to authenticate themselves.


The authorization server may establish a client authentication for a public client, but it **MUST NOT** rely on the authentication to identify the client


The clients **MUST NEVER** use more than one authentication method for each request.

###### 5. Client Password:
Client are assigned a password to authenticate with the authorization server, they may use the HTTP authenticate scheme recommended to use so the authorization server knows the format of the authentication request. 
The authorization server must support the BASIC HTTP authentication scheme to authenticate the clients that were issued a password. 

The username is the client identifier encoded using a urlencoder, the password is the assigned password encoded using the same encoder used to encode the identifier, they are placed together with a ':' seperating them before they are encoded

- **_example_:**
Encode --> (client_id):(client_password) = czZCaGRSa3F0Mzo3RmpmcDBaQnIxS3REUmJuZlZkbUl3

it is then placed in the authorization header

**Authorization: Basic** (the method used for encoding) **czZCaGRSa3F0Mzo3RmpmcDBaQnIxS3REUmJuZlZkbUl3**


###### _#TLS is still use to secure the request as the HHTP BASIC authentication scheme doesn't protect the client credentials_


For clients unable to use HTTP Basic Authentication scheme can use add the credentials in the request body using the headers
###### #Not recommended to use and should be allowed for clients unable to use HTTP Basic Authentication scheme


client_id: (the client identifier)



client_secret: (the client password assigned by the authorization server)
alsop



The client **MUST NEVER** add the credentials in the request URI



##### Other authentication method
The client can use other authentication methods according to the security requirements of the authorization server and if its supported by authorization server. But when using the other authentication methods the authorization server must define a mapping between the client identifier and the authentication scheme.





 
##### Important questions / doubts: 
 Why use Client authentication for public clients if its not reliable to identify them? And what can be used to securely identify a Public client?

 **#ANS:** Client authentication is not only used to identify and authenticate the client but it also helps the authorization server to find the registration details of the client like client type and  Scope, state and duration of access token, etc.


The authorization implements parameters like PKCE to securely identify the public client (we will learn more about PKCE later on).

---

 
#### Section 3: Protocol Endpoints
---

**STATUS:**

 
 **Date of completion:**

 
 ##### Key concepts understood:

 
 ##### Important questions / doubts:

 
 
#### Section 4: Authorization Grants
---

**STATUS:**

 
 **Date of completion:**

 
 ##### Key concepts understood:

 
 ##### Important questions / doubts:

 
 
#### Section 5: Issuing an Access Token
---

**STATUS:**

 
 **Date of completion:**

 
 ##### Key concepts understood:

 
 ##### Important questions / doubts:

 
 
#### Section 6: Refreshing an Access Token
---

**STATUS:**

 
 **Date of completion:**

 
 ##### Key concepts understood:

 
 ##### Important questions / doubts:

 
 
#### Section 10: Security Considerations
---

**STATUS:**

 
 **Date of completion:**

 
 ##### Key concepts understood:

 
 ##### Important questions / doubts:

 
 
