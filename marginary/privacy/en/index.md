---
layout: policy
lang: en
title: Marginary Privacy Policy
permalink: /marginary/privacy/en/
sitemap: true
---

[한국어](/marginary/privacy/)

Kijige Studio ("we") operates the Chrome extension Marginary (the "Service"). This policy explains what information the Service handles, why, and how it is protected. We process personal information in accordance with the Personal Information Protection Act of the Republic of Korea. If the two language versions differ, the Korean version prevails.

- Effective date: December 28, 2026

## At a glance

- The Service summarizes the YouTube video you are watching with your own AI account.
- **We do not run a server, and we do not receive your data.** Everything the Service handles is stored in your browser.
- Only after you consent, the Service sends video data and your questions to the one AI company you chose (OpenAI or Anthropic). The data goes directly from your browser to that company.
- The Service does not use advertising, analytics, or tracking tools. It does not collect your YouTube watch history.

## 1. Purposes

The Service handles information only for these purposes. If a purpose changes, we will ask for your consent again inside the extension.

1. **Video summaries:** creating the Article, Timeline, and Script (including translation).
2. **AI chat:** answering your questions about the video.
3. **AI account connection:** sending requests to the AI company with your ChatGPT subscription or API key.

## 2. Information handled

| Information | Purpose | Where it is stored |
|---|---|---|
| The video's title, channel name, length, chapters, captions, and scene images | Summaries, translation, and chat answers | Your browser |
| The video's description | Finding chapters. The full description is not sent to the AI | Your browser |
| Screen images of scenes you watched after summarizing | Making the images in the article sharper. Not sent to the AI | Your browser |
| Questions you write and the AI's answers | Chat | Your browser |
| API key | Requests to the AI company you chose | Your browser. It is not encrypted |
| ChatGPT login token | Requests through your ChatGPT subscription | Your browser's memory. It disappears when you close the browser |
| Identifiers for ChatGPT login: a randomly generated installation identifier and an app identifier provided by OpenAI | OpenAI login. The installation identifier is sent to OpenAI | Your browser |
| Settings (language, model, consent status) | Running the extension | Your browser |

- The Service does not ask for your name, email address, or phone number. There is no sign-up.
- The ChatGPT login also requests profile and email permissions from OpenAI. The Service does not read or store your name or email address.
- Your questions are sent to the AI company. Please do not write sensitive personal information in them.

### Browser permissions

| Permission | Why |
|---|---|
| `storage`, `unlimitedStorage` | Stores settings, API keys, and summaries in your browser. Summaries include scene images and can exceed the default storage limit. |
| `webNavigation` | When ChatGPT login finishes, the browser goes to `http://127.0.0.1:1455/auth/callback`. The Service detects only this navigation to complete the login. It does not read any other browsing history. |
| Access to `www.youtube.com` | Adds the summary panel to the video page and reads captions and preview images. |
| Access to `api.openai.com`, `auth.openai.com`, `api.anthropic.com` | Logs in with your account or API key and requests summaries. |

## 3. Retention and deletion

We do not receive any information, so we keep none. You can delete the information stored in your browser as follows.

| Information | How long it is kept and how to delete it |
|---|---|
| Summaries, questions, and answers | Until you delete them. You can delete summaries one at a time in `요약 목록` (Summary list) |
| API key | Until you click `해제` (Disconnect) in the settings |
| ChatGPT login token | Until you disconnect ChatGPT or close the browser |
| Login identifiers and settings | Until you remove the extension |

- When you remove the extension, all information it stored in your browser is deleted.
- Information sent to an AI company is kept under that company's policy. To delete it, make a request through that company's process.
- No information is kept because a law requires it.

## 4. Sharing, outsourcing, and transfer abroad

### A. Sharing and outsourcing

We do not receive your information, and we do not share or sell it to third parties. We do not outsource the processing of personal information to anyone.

### B. Transfer to the AI company you chose

With your consent, the Service sends information directly from your browser to the one AI company you chose. Both companies are based in the United States, so this information is transferred outside Korea.

| Item | Details |
|---|---|
| Recipient | OpenAI or Anthropic, whichever you chose |
| Contact | [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy/), [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy) |
| Country | The United States and other countries where each company processes data |
| When and how | When you summarize, ask a question, or open the Script tab of a video that needs translation. Sent encrypted over HTTPS |
| Information | The video's title, channel name, length, chapters, captions, and scene images; your questions; your API key or ChatGPT login token for authentication; the installation identifier when you log in to ChatGPT |
| Purpose | Generating summaries, translations, and chat answers; authenticating your account |
| Retention | Under each AI company's policy |

**How to refuse the transfer, and what happens**

- When you first use the Service, a consent screen for sending data appears. Nothing is sent to an AI company before you consent.
- If you do not consent, you cannot use summaries, translation, or chat.
- If you already consented, disconnect your AI account in the settings or remove the extension to stop the transfer.

### C. Communication with YouTube

The Service communicates with YouTube when it reads video information and preview images, in the same way as when you watch YouTube. Information YouTube handles is governed by the [Google Privacy Policy](https://policies.google.com/privacy).

## 5. Your rights

You can view, correct, or delete your information, or ask us to stop processing it, at any time.

- **View and delete:** all of the Service's information is in your browser. You can view and delete summaries in `요약 목록` (Summary list).
- **Stop processing:** disconnect your AI account in the settings, or remove the extension.
- **Information sent to an AI company:** request access or deletion through that company's process.
- **Contact:** email the privacy officer in [section 7](#7-privacy-officer). We will reply without delay. A legal representative or an authorized person may also contact us.

## 6. Security and automatic collection

### A. Security measures

1. We do not run a server and do not receive your information.
2. All communication with AI companies is encrypted with HTTPS.
3. API keys, settings, and summaries are kept in storage that only the extension can read. YouTube pages cannot read it.
4. The ChatGPT login token is not written to disk and disappears when you close the browser.
5. All code is included in the extension package. The Service does not download and run code from outside.

Your API key is stored in your browser without encryption. Do not connect an API key on a computer that other people use.

### B. Automatic collection

The Service sets no cookies and uses no advertising, analytics, or tracking tools, so there is no automatic collection to opt out of.

## 7. Privacy officer

| Item | Details |
|---|---|
| Name | Hevin Mun |
| Title | Owner |
| Email | [hevinxx@gmail.com](mailto:hevinxx@gmail.com) |

## 8. Children

The Service is not directed to children under 14, and we do not receive children's personal information. The Service requires an OpenAI or Anthropic account, and you must follow each company's age requirements.

## 9. Remedies (Korea)

For advice or dispute resolution about a privacy violation, you can contact these Korean agencies.

| Agency | Phone | Website |
|---|---|---|
| Personal Information Dispute Mediation Committee | 1833-6972 | [www.kopico.go.kr](https://www.kopico.go.kr) |
| Privacy Incident Report Center (KISA) | 118 | [privacy.kisa.or.kr](https://privacy.kisa.or.kr) |
| Supreme Prosecutors' Office | 1301 | [www.spo.go.kr](https://www.spo.go.kr) |
| Korean National Police Agency | 182 | [ecrm.cyber.go.kr](https://ecrm.cyber.go.kr) |

## 10. Limited Use

The use of information received by Marginary adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## 11. Changes

If we change this policy, we will post it on this page and record the effective date and the change below. If the way information is used changes, we will ask for your consent again inside the extension.

| Effective date | Change |
|---|---|
| December 28, 2026 | First version |
