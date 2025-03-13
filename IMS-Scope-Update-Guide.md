# IMS Scope Updates

## Overview
IMS scope updates must align with the IMS portal scopes. Any modifications must be confirmed, as they could potentially trigger a Critical Service Outage (CSO).

## Current Clients Used on DC Milo
Below are the IMS client configurations for the **Stage** and **Production** environments:

- **Production:** [IMS Client - Acrobat Milo Guest (Prod)](https://imss.corp.adobe.com/#/client/prod/acrobatmiloguest)
- **Stage:** [IMS Client - Acrobat Milo Guest (Stage)](https://imss.corp.adobe.com/#/client/stage/acrobatmiloguest)

## Validation Process
1. Before making any changes, verify that the required scope updates are correctly reflected in the IMS portal.
2. Confirm with the responsible engineering team before deployment.
3. Test updates in **Stage** before promoting to **Production**.
4. Monitor the deployment and ensure no service disruptions occur.
5. If issues arise, revert to the last known stable configuration.

## Notes
- Ensure that all changes are properly documented in the change management system.
- Keep stakeholders informed about scope updates to avoid unexpected issues.
- Follow best practices for **pre-deployment validation and post-deployment monitoring** to mitigate risks.