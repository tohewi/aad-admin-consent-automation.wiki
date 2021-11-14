# Automating Azure Admin Consent Grants

## Background
When managing Authorization using CI/CD, Your automats need to be able to read data from Azure AD. Nowadays that is done using MS Graph API. Of course there can be variation in how corporations want to manage _Read_ not to mention _Read/Write_ access to Azure AD, but I have recently been working in an environment, where not even _Read_ access was automatically granted for fetching full list of users or groups. This of course applies to _Application_ level permissions and not to the case where your own credentials are used to get your data or some other data you have been granted access to (Delegated permissions).

## Why lack of Admin grant is a problem?
I am doing Authorization automatically as part of Onboarding automation and also within CI/CD pipelines. Performing authorization is impossible if no access to Azure AD is granted. Access to Groups is usually sufficient as the authorization model i have developed is using groups to manage access to resources and data.  

Another problem arises from trying to get automated and manual processes to work together especially if manual steps would exist in the middle of automated process. That tends to lead into waste: manual processes have variance in quality, deliverable outcomes and turn around time. That in turn turns into extra quality assurance work on the automation to try to detect errors in manual process to not to proceed with automated steps if pre-requisites are not met.

## Requirements for solution
1. Consent grant execution shall fit in into existing Onboarding Automation process.
1. Consent grant shall be automated and require 0 manual work.
1. Consent grant shall be possible to limit to a particular API (MS Graph API).
1. Consent grant shall be possible to limit to a particular permission or set of permissions (GroupMember.Read.All).
1. Consent grant shall be duty wise segregated and Identity granting grant shall not be able to request or configure API permissions.

# Existing Onboarding Automation process
## technology
## functionality


## Prerequisites: 
If You do want to restrict access to what can be granted and who can perform grants, Premium licensed Azure AD is needed. Consent Policies are part of Premium license offering (per 11/2021).


https://docs.microsoft.com/fi-fi/azure/active-directory/manage-apps/manage-app-consent-policies
https://docs.microsoft.com/en-us/azure/active-directory/roles/custom-consent-permissions
