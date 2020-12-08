Describes how authentication. Describes SRS API Key life cycle and how to use it to authorize API calls.<br/>
SRSuses vCenter Server SSO it is registered to as Identity and Authentication Server. SRS does not apply any role-based access control to its features. Any vSphere user that can authenticate in vCenter Server SSO can access the SRS feature. SRS establishes PowerCLI connections to vCenter Servers on behalf of the authenticated user. PowerCLI scripts run on behalf of the authenticated user.<br/>
<br/>
Authentication API is
```
POST /api/auth/login
```
SRS uses the credential provided to this API to exchange them for SSO Token. If this operation is successful SRS issues a unique API Key. The API Key is returned in the `X-SRS-API-KEY` header in the response.
```
connection: keep-alive
content-length: 0
date: Wed, 11 Nov 2020 14:37:59
GMTserver: nginx/1.19.1
strict-transport-security: max-age=15724800;
includeSubDomains
x-srs-api-key: fca89590-e011-4de9-ab8f-890309ff35da
```
The API Key is valid for a limited period of time. It should be used to authorize other API operations.<br/>
To authorize an API operation with give API Key client has to provide `x-srs-api-key` header with the request.
The lifetime of the API key is renewed with any API call. If there is no API call with the given API Key for the validity period of time (30 minutes). <br/>
SRS invalidates this API Key and deletes all resources associated with the given API Key.<br/>

API Key can be revoked by calling
```
POST /api/auth/logout
```