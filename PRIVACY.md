# Privacy Policy — ApexLABSS Reel Command Center

**Effective Date:** December 30, 2026  
**Operator:** ApexLABSS (`maxszz`)

## 1. Overview
ApexLABSS Reel Command Center is a local desktop tool used internally to upload videos and review basic channel activity on authorized YouTube channels via the YouTube Data API v3. It is not offered as a public cloud service.

## 2. Information Accessed
When you authorize a YouTube channel through Google OAuth 2.0, the tool accesses only the data needed to operate the dashboard:
- Basic YouTube channel details (channel title, ID, and handle) to display and switch between connected accounts
- Permission to upload videos and set video metadata (title, description, tags, privacy status, and optional publish schedule)
- Channel statistics and video comments when requested in the dashboard

## 3. How Data Is Stored and Used
- **Local storage only:** OAuth access/refresh tokens and client configuration files are stored strictly on the operator's local computer.
- **No external servers or sharing:** No Google user data is sent to remote servers, sold, rented, used for advertising, or shared with third parties.
- **Limited Use:** Use and handling of information received from Google APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements.

## 4. Data Retention and Revoking Access
Stored OAuth credentials remain on the local computer only while needed to run the tool. You can disconnect a channel at any time by:
1. Removing the saved account from the dashboard (which deletes its local token file), and/or
2. Revoking access in your Google Account permissions at https://myaccount.google.com/permissions.

## 5. Changes and Contact
Updates to this policy will be posted directly in this repository. For questions or requests regarding this tool, open an issue in the Issues tab of this GitHub repository.
