# Okta to Microsoft Entra ID IAM Migration

## Review the Okta tenant

Reviewed existing Okta tenant configuration by documenting users, group structure, and which applications were assigned to each group.

![Okta users](images/01-okta-users.png)

## Map groups

Built an Okta to Entra migration mapping by matching Okta groups to target Microsoft Entra security groups, keeping the same access intent for IT Admins, HR, Contractors, and Sales.

![Okta groups](images/02-okta-groups.png)

![Slack assigned to the Contractors group](images/03-okta-app-assignment.png)

## Connect to Microsoft Graph

Connected to Microsoft Graph PowerShell and validated connectivity using Microsoft Graph queries before making any changes.

![Connecting to Microsoft Graph](images/04-connect-graph-powershell.png)

Hit permission and authentication issues in Graph PowerShell and resolved them by granting admin consent to Microsoft Graph Command Line Tools.

## Create groups and users

Created the target Entra security groups in bulk using Microsoft Graph PowerShell.

Created Entra user accounts to mirror the Okta users, using bulk Microsoft Graph PowerShell commands and confirming the users appeared under Entra ID Users in the portal.

![Bulk user creation](images/05-create-entra-users.png)

Added the newly created Entra users into the correct Entra groups using PowerShell based on the Okta group membership mapping, then verified membership counts for each group.

![Adding users to groups](images/06-add-group-members.png)

## Application access

Attempted to migrate application access by adding the Slack enterprise application and assigning the Contractors users, mirroring Okta group based app assignment. Tenant limitations prevented group based enterprise app assignment.

![Group assignment unavailable at this plan level](images/07-group-assignment-limit.png)

Confirmed Slack SAML migration could not be completed without a verified custom domain, documented the dependency, and treated it as a migration prerequisite rather than a configuration failure.

![Slack SAML configuration](images/08-slack-saml.png)

## Zero Trust controls

Attempted to create Conditional Access policies to apply Zero Trust controls and confirmed policy creation was blocked in the tenant due to licensing requirements.

![Entra admin center](images/09-permissions-management.png)

Attempted to configure Privileged Identity Management role assignments and confirmed configuration was visible but blocked without Entra ID P2.

![Privileged Identity Management](images/10-pim-requires-p2.png)

## Outcome

Produced migration notes covering what was successfully migrated (users, groups, access model) and what required prerequisites (SAML app trust, licensing, conditional access, privileged identity management).
