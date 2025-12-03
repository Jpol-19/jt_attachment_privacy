# Privacy Policy for Fulcrum Attachment Uploader

**Last Updated:** December 3, 2025

## Overview

Fulcrum Attachment Uploader is a Chrome extension designed to streamline the process of uploading attachments to the Fulcrum ERP system. This privacy policy explains how the extension collects, uses, and protects your information.

## Information We Collect

### API Token
- **What:** Your Fulcrum API authentication token
- **Purpose:** To authenticate your file uploads to the Fulcrum API
- **Storage:** Stored locally on your device using Chrome's secure storage API (`chrome.storage.local`)
- **Transmission:** Only sent to `api.fulcrumpro.com` in Authorization headers during file uploads

### URL Information
- **What:** The current page URL when using the extension on Fulcrum pages
- **Purpose:** To extract Job ID and Item ID for proper attachment categorization
- **Storage:** Not stored; extracted only when the extension popup is opened
- **Transmission:** Not transmitted anywhere; used locally only

### File Data
- **What:** Files you choose to upload (from disk or camera)
- **Purpose:** To upload as attachments to Fulcrum items
- **Storage:** Not stored by the extension; transmitted directly to Fulcrum API
- **Transmission:** Sent only to `api.fulcrumpro.com` via secure HTTPS

## How We Use Information

1. **API Token:** Used exclusively to authenticate requests to the Fulcrum API
2. **URL Data:** Parsed locally to identify the Job and Item context for uploads
3. **Files:** Transmitted directly to Fulcrum's attachment API endpoint

## Data Sharing

We do not share, sell, or transmit your data to any third parties except:
- **Fulcrum API:** Your API token and uploaded files are sent to `api.fulcrumpro.com` as required for the extension's functionality

## Data Storage and Security

- **Local Storage:** Your API token is stored locally on your device using Chrome's encrypted storage mechanism
- **No Cloud Storage:** We do not maintain any servers or cloud storage
- **No Analytics:** We do not collect usage analytics or telemetry
- **No Tracking:** We do not track your browsing activity

## Permissions Explained

### `activeTab`
- **Reason:** To read the current tab's URL and extract Job/Item IDs from Fulcrum pages
- **Scope:** Only when you click the extension icon

### `storage`
- **Reason:** To securely save your API token locally on your device
- **Scope:** Limited to extension data only

### `host_permissions` for `*.fulcrumpro.com` and `api.fulcrumpro.com`
- **Reason:** To allow the extension to work on Fulcrum pages and communicate with the Fulcrum API
- **Scope:** Only Fulcrum domains

## Camera Access

- **When Requested:** Only when you click "Take Photo with Camera"
- **Permission:** Browser will prompt for camera permission
- **Usage:** Captures a single photo frame
- **Storage:** Photo is converted to a JPEG file for immediate upload; not permanently stored by extension
- **Access Termination:** Camera stream is immediately closed after photo capture

## Data Retention

- **API Token:** Retained locally until you manually clear it or uninstall the extension
- **Files:** Not retained; transmitted directly to Fulcrum
- **Other Data:** No other data is retained

## Your Rights

You have the right to:
- **Access:** View your stored API token in the extension settings
- **Delete:** Remove your API token by clicking "Clear Token" in the extension or uninstalling
- **Revoke:** Revoke the API token through your Fulcrum account settings

## Changes to Privacy Policy

We may update this privacy policy to reflect changes in the extension or legal requirements. Changes will be reflected in the "Last Updated" date above.

## Contact Information

This extension is developed for internal use with Fulcrum ERP systems. For questions or concerns about this privacy policy:

- **Repository Issues:** [Your repository URL if applicable]
- **Email:** [Your organization's contact email]

## Compliance

This extension:
- Does not collect personally identifiable information beyond what's necessary for functionality
- Stores data locally on your device
- Does not sell or share data with third parties
- Operates in compliance with Chrome Web Store Developer Program Policies

## Children's Privacy

This extension is not intended for use by individuals under the age of 13. We do not knowingly collect information from children.

## Third-Party Services

The extension communicates exclusively with:
- **Fulcrum API** (`api.fulcrumpro.com`): For file uploads and authentication

Fulcrum's privacy practices are governed by their own privacy policy, which you should review separately.

---

By using the Fulcrum Attachment Uploader extension, you acknowledge that you have read and understood this privacy policy.
