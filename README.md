# @n8n-dev/n8n-nodes-amazonaws-iam

![amazonaws-iam Banner](banner.svg)

[![npm version](https://img.shields.io/npm/v/@n8n-dev/n8n-nodes-amazonaws-iam.svg)](https://www.npmjs.com/package/@n8n-dev/n8n-nodes-amazonaws-iam)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

**Stop writing amazonaws-iam API integrations by hand.**

Every time you connect n8n to amazonaws-iam, you waste hours mapping endpoints, defining parameters, and debugging schemas. You copy-paste from docs, fix edge cases, and pray nothing breaks.

**What if connecting n8n to amazonaws-iam took 5 minutes, not half a day?**

This node gives you **1+ resources** out of the box: **Default**: with full CRUD operations, typed parameters, and zero manual configuration.

---

## What You Get

- **Zero boilerplate**: Resources, operations, and fields are pre-configured and ready to use
- **Full CRUD**: Create, read, update, and delete support where the API allows it
- **Typed parameters**: No more guessing field types
- **Built-in auth**: API key authentication, ready to go
- **Declarative**: Native n8n performance, no custom execute() overhead

---

## Install

```bash
npm install @n8n-dev/n8n-nodes-amazonaws-iam
```

**Or in n8n:**
1. **Settings → Community Nodes → Install**
2. Search: `@n8n-dev/n8n-nodes-amazonaws-iam`
3. Click **Install**

---

## Quick Start

1. Install the node (above)
2. Add credentials: **amazonaws-iam API** → paste your API key
3. Drag the **amazonaws-iam** node into your workflow
4. Pick a resource → pick an operation → done.

That's it. No configuration files. No code. It just works.

---

## Resources

<details>
<summary><b>Default</b> (316 operations)</summary>

- Get Add Client ID To Open ID Connect Provider
- Post Add Client ID To Open ID Connect Provider
- Get Add Role To Instance Profile
- Post Add Role To Instance Profile
- Get Add User To Group
- Post Add User To Group
- Get Attach Group Policy
- Post Attach Group Policy
- Get Attach Role Policy
- Post Attach Role Policy
- Get Attach User Policy
- Post Attach User Policy
- Get Change Password
- Post Change Password
- Get Create Access Key
- Post Create Access Key
- Get Create Account Alias
- Post Create Account Alias
- Get Create Group
- Post Create Group
- Get Create Instance Profile
- Post Create Instance Profile
- Get Create Login Profile
- Post Create Login Profile
- Get Create Open ID Connect Provider
- Post Create Open ID Connect Provider
- Get Create Policy
- Post Create Policy
- Get Create Policy Version
- Post Create Policy Version
- Get Create Role
- Post Create Role
- Get Create SAML Provider
- Post Create SAML Provider
- Get Create Service Linked Role
- Post Create Service Linked Role
- Get Create Service Specific Credential
- Post Create Service Specific Credential
- Get Create User
- Post Create User
- Get Create Virtual MFA Device
- Post Create Virtual MFA Device
- Get Deactivate MFA Device
- Post Deactivate MFA Device
- Get Delete Access Key
- Post Delete Access Key
- Get Delete Account Alias
- Post Delete Account Alias
- Get Delete Account Password Policy
- Post Delete Account Password Policy
- Get Delete Group
- Post Delete Group
- Get Delete Group Policy
- Post Delete Group Policy
- Get Delete Instance Profile
- Post Delete Instance Profile
- Get Delete Login Profile
- Post Delete Login Profile
- Get Delete Open ID Connect Provider
- Post Delete Open ID Connect Provider
- Get Delete Policy
- Post Delete Policy
- Get Delete Policy Version
- Post Delete Policy Version
- Get Delete Role
- Post Delete Role
- Get Delete Role Permissions Boundary
- Post Delete Role Permissions Boundary
- Get Delete Role Policy
- Post Delete Role Policy
- Get Delete SAML Provider
- Post Delete SAML Provider
- Get Delete SSH Public Key
- Post Delete SSH Public Key
- Get Delete Server Certificate
- Post Delete Server Certificate
- Get Delete Service Linked Role
- Post Delete Service Linked Role
- Get Delete Service Specific Credential
- Post Delete Service Specific Credential
- Get Delete Signing Certificate
- Post Delete Signing Certificate
- Get Delete User
- Post Delete User
- Get Delete User Permissions Boundary
- Post Delete User Permissions Boundary
- Get Delete User Policy
- Post Delete User Policy
- Get Delete Virtual MFA Device
- Post Delete Virtual MFA Device
- Get Detach Group Policy
- Post Detach Group Policy
- Get Detach Role Policy
- Post Detach Role Policy
- Get Detach User Policy
- Post Detach User Policy
- Get Enable MFA Device
- Post Enable MFA Device
- Get Generate Credential Report
- Post Generate Credential Report
- Get Generate Organizations Access Report
- Post Generate Organizations Access Report
- Get Generate Service Last Accessed Details
- Post Generate Service Last Accessed Details
- Get Get Access Key Last Used
- Post Get Access Key Last Used
- Get Get Account Authorization Details
- Post Get Account Authorization Details
- Get Get Account Password Policy
- Post Get Account Password Policy
- Get Get Account Summary
- Post Get Account Summary
- Get Get Context Keys For Custom Policy
- Post Get Context Keys For Custom Policy
- Get Get Context Keys For Principal Policy
- Post Get Context Keys For Principal Policy
- Get Get Credential Report
- Post Get Credential Report
- Get Get Group
- Post Get Group
- Get Get Group Policy
- Post Get Group Policy
- Get Get Instance Profile
- Post Get Instance Profile
- Get Get Login Profile
- Post Get Login Profile
- Get Get Open ID Connect Provider
- Post Get Open ID Connect Provider
- Get Get Organizations Access Report
- Post Get Organizations Access Report
- Get Get Policy
- Post Get Policy
- Get Get Policy Version
- Post Get Policy Version
- Get Get Role
- Post Get Role
- Get Get Role Policy
- Post Get Role Policy
- Get Get SAML Provider
- Post Get SAML Provider
- Get Get SSH Public Key
- Post Get SSH Public Key
- Get Get Server Certificate
- Post Get Server Certificate
- Get Get Service Last Accessed Details
- Post Get Service Last Accessed Details
- Get Get Service Last Accessed Details With Entities
- Post Get Service Last Accessed Details With Entities
- Get Get Service Linked Role Deletion Status
- Post Get Service Linked Role Deletion Status
- Get Get User
- Post Get User
- Get Get User Policy
- Post Get User Policy
- Get List Access Keys
- Post List Access Keys
- Get List Account Aliases
- Post List Account Aliases
- Get List Attached Group Policies
- Post List Attached Group Policies
- Get List Attached Role Policies
- Post List Attached Role Policies
- Get List Attached User Policies
- Post List Attached User Policies
- Get List Entities For Policy
- Post List Entities For Policy
- Get List Group Policies
- Post List Group Policies
- Get List Groups
- Post List Groups
- Get List Groups For User
- Post List Groups For User
- Get List Instance Profile Tags
- Post List Instance Profile Tags
- Get List Instance Profiles
- Post List Instance Profiles
- Get List Instance Profiles For Role
- Post List Instance Profiles For Role
- Get List MFA Device Tags
- Post List MFA Device Tags
- Get List MFA Devices
- Post List MFA Devices
- Get List Open ID Connect Provider Tags
- Post List Open ID Connect Provider Tags
- Get List Open ID Connect Providers
- Post List Open ID Connect Providers
- Get List Policies
- Post List Policies
- Get List Policies Granting Service Access
- Post List Policies Granting Service Access
- Get List Policy Tags
- Post List Policy Tags
- Get List Policy Versions
- Post List Policy Versions
- Get List Role Policies
- Post List Role Policies
- Get List Role Tags
- Post List Role Tags
- Get List Roles
- Post List Roles
- Get List SAML Provider Tags
- Post List SAML Provider Tags
- Get List SAML Providers
- Post List SAML Providers
- Get List SSH Public Keys
- Post List SSH Public Keys
- Get List Server Certificate Tags
- Post List Server Certificate Tags
- Get List Server Certificates
- Post List Server Certificates
- Get List Service Specific Credentials
- Post List Service Specific Credentials
- Get List Signing Certificates
- Post List Signing Certificates
- Get List User Policies
- Post List User Policies
- Get List User Tags
- Post List User Tags
- Get List Users
- Post List Users
- Get List Virtual MFA Devices
- Post List Virtual MFA Devices
- Get Put Group Policy
- Post Put Group Policy
- Get Put Role Permissions Boundary
- Post Put Role Permissions Boundary
- Get Put Role Policy
- Post Put Role Policy
- Get Put User Permissions Boundary
- Post Put User Permissions Boundary
- Get Put User Policy
- Post Put User Policy
- Get Remove Client ID From Open ID Connect Provider
- Post Remove Client ID From Open ID Connect Provider
- Get Remove Role From Instance Profile
- Post Remove Role From Instance Profile
- Get Remove User From Group
- Post Remove User From Group
- Get Reset Service Specific Credential
- Post Reset Service Specific Credential
- Get Resync MFA Device
- Post Resync MFA Device
- Get Set Default Policy Version
- Post Set Default Policy Version
- Get Set Security Token Service Preferences
- Post Set Security Token Service Preferences
- Get Simulate Custom Policy
- Post Simulate Custom Policy
- Get Simulate Principal Policy
- Post Simulate Principal Policy
- Get Tag Instance Profile
- Post Tag Instance Profile
- Get Tag MFA Device
- Post Tag MFA Device
- Get Tag Open ID Connect Provider
- Post Tag Open ID Connect Provider
- Get Tag Policy
- Post Tag Policy
- Get Tag Role
- Post Tag Role
- Get Tag SAML Provider
- Post Tag SAML Provider
- Get Tag Server Certificate
- Post Tag Server Certificate
- Get Tag User
- Post Tag User
- Get Untag Instance Profile
- Post Untag Instance Profile
- Get Untag MFA Device
- Post Untag MFA Device
- Get Untag Open ID Connect Provider
- Post Untag Open ID Connect Provider
- Get Untag Policy
- Post Untag Policy
- Get Untag Role
- Post Untag Role
- Get Untag SAML Provider
- Post Untag SAML Provider
- Get Untag Server Certificate
- Post Untag Server Certificate
- Get Untag User
- Post Untag User
- Get Update Access Key
- Post Update Access Key
- Get Update Account Password Policy
- Post Update Account Password Policy
- Get Update Assume Role Policy
- Post Update Assume Role Policy
- Get Update Group
- Post Update Group
- Get Update Login Profile
- Post Update Login Profile
- Get Update Open ID Connect Provider Thumbprint
- Post Update Open ID Connect Provider Thumbprint
- Get Update Role
- Post Update Role
- Get Update Role Description
- Post Update Role Description
- Get Update SAML Provider
- Post Update SAML Provider
- Get Update SSH Public Key
- Post Update SSH Public Key
- Get Update Server Certificate
- Post Update Server Certificate
- Get Update Service Specific Credential
- Post Update Service Specific Credential
- Get Update Signing Certificate
- Post Update Signing Certificate
- Get Update User
- Post Update User
- Get Upload SSH Public Key
- Post Upload SSH Public Key
- Get Upload Server Certificate
- Post Upload Server Certificate
- Get Upload Signing Certificate
- Post Upload Signing Certificate

</details>

---

## Why This Node?

**Without this node:**
- Hours of manual API integration
- Copy-pasting from amazonaws-iam docs
- Debugging auth, pagination, error handling
- Maintaining your own client code

**With this node:**
- Install → configure → use. 5 minutes.
- Auto-generated from the official amazonaws-iam OpenAPI spec
- Always up to date when the API changes
- Native n8n performance

---

## Auto-Generated
This node was auto-generated from the official **amazonaws-iam** OpenAPI specification using
[@n8n-dev/n8n-openapi-node-ultimate](https://github.com/kelvinzer0/n8n-openapi-node-ultimate),
then validated against the live API so you get accurate types and real parameters, not guesswork.

When the amazonaws-iam API updates, this node updates too.

---

## Support This Project

If this node saved you hours of work, consider supporting continued development, new APIs, better error handling, and faster updates.

[![Keep It Moving.](https://crypto-donate.insidexofficial.workers.dev/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0/badge)](https://n8n-code.github.io/membership/#/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0)

---

## License

MIT © [kelvinzer0](https://github.com/n8n-code)
