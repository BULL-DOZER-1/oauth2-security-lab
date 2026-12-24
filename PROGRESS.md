---Project Progress---

-Project Overview-

. Project: OAuth 2.0 Security Lab

. Repository: https://github.com/BULL-DOZER-1/oauth2-security-lab

. Started: 23 December 2026

. last updated: 24/12/26 07:27 PM 

. Current Phase: Learning


-Learning status-

1. # RFC 6749 – OAuth 2.0 Framework


Status:- In progress 

Currently studying:- - Section 3: Protocol Endpoints

Study Plan:

- ### _Section 1: Introduction._
- --



 Date of completion: 24/12/26 01:08 AM
 
 Key concepts understood:
 
1. #### ROLES:
- ##### Resource Owner:
The entity capable of granting access to a protected resource to a client requesting the resource. When the resource owner is a person, it is referred to as an end-user 
- ##### Client:
the application that requests and access the protected resource on behalf of the resource owner after the getting the authorization grant from the resource owner
- ##### Authorization Server:
The server that the authorizes the client the client to access the protected after authenticating the resource owner and validating the authorization. 
- ##### Resource Server:
The server that hosts the protected resource and is capable of the accepting and validating access token.

2. #### Authorization Grant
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

3. #### Access Token:
A key obtained by the handing in the authorization grant to access the protected resource in the    server
- ##### Protocol flow:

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
        

4. #### Refresh Token:
a token obtained by the client along side auth grant, used the get a new grant with less or equal scope when the current grant expires or become invalid 

- ##### Protocol Flow with the Refresh token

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
        
Important questions / doubts: 

NO DOUBTS

---
- ### _Section 2: Client Registration_
---
 Date of completion: 24/12/26 4:42pm 
 Key concepts understood:
1. #### Client Registration:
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

2. #### Client type:
Client type is the way to define a client based on its ability to authenticate securely with the authorization server. Client type is based on the authorization server definition of secure authentication and the level of exposure of the client credentials the authorization server assigns grant type according to the client type of the client. There is primarily 2 client types

- ###### Confidential client:
Client capable of maintaining the confidentiality of their credentials, usually clients implemented on a secure backend server with restrictive access to client credentials, or capable of secure client authentication with other means

- ###### Public clients:
Client incapable of maintaining the confidentiality of their credentials, mainly apps running natively on the device or web application executing inside the browser, They don't have a backend server to secure client credentials securely.

3. #### Client Identifiers:
the authorization server assigns the registered the client with a client identifiers which is basically a string containing registration info of the client. It can't be used for client authentication as its publicly exposed 

4. #### Client authentication:
A way to identify and make sure the client making the request is the same as the one registered with authorization server 


 
 Important questions / doubts:
 
- Section 3: Protocol Endpoints
 Date of completion:
 Key concepts understood:
 Important questions / doubts:
 
- Section 4: Authorization Grants
 Date of completion:
 Key concepts understood:
 Important questions / doubts:
 
- Section 5: Issuing an Access Token
 Date of completion:
 Key concepts understood:
 Important questions / doubts:
 
- Section 6: Refreshing an Access Token
 Date of completion:
 Key concepts understood:
 Important questions / doubts:
 
- Section 10: Security Considerations
 Date of completion:
 Key concepts understood:
 Important questions / doubts:
 

