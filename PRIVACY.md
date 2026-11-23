# Privacy Policy — FrameSpike AutoUploader

**Effective Date:** November 23, 2026  
**Contact:** framespike.media@gmail.com  

## 1. Information We Collect
FrameSpike AutoUploader adheres to strict data minimization principles. When you authorize your TikTok account via OAuth 2.0, the Application collects and stores only:
- **Basic Profile Identifier:** TikTok `open_id` and display name (`user.info.basic`) to verify the connected channel.
- **Authentication Tokens:** OAuth 2.0 `access_token` and `refresh_token` required to upload and publish video files on your behalf.

## 2. How We Use Information
Collected credentials are used exclusively to:
- Authenticate API requests to TikTok's Content Posting API.
- Upload rendered `.mp4` video clips and user-configured metadata (titles, hashtags, privacy settings) to your TikTok account.

## 3. Data Storage & Retention
- All OAuth tokens and configuration credentials are stored locally in restricted, access-controlled server directories (`config/tiktok_token.json`).
- Temporary video files are automatically deleted from local storage immediately after successful upload confirmation.
- We do **not** sell, rent, trade, or share any user data, tokens, or analytics with third parties.

## 4. Data Deletion & Revocation
You can revoke the Application's access at any time via your TikTok mobile app (**Settings and privacy → Security → Manage app permissions**). Upon revocation or request via `framespike.media@gmail.com`, all locally stored tokens are permanently deleted.
