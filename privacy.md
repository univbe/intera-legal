---
title: Intera — Privacy Policy
---

# Intera — Privacy Policy

**Last updated: December 2, 2026**

## 1. Introduction

Intera is a free educational application designed to help users explore their interests by comparing self-reported preferences with AI-assisted analysis of short-form video viewing sessions.

This Privacy Policy explains how Intera processes, uses, stores and protects information.

## 2. Information We Process

Intera may process the following information:

- Self-reported interests and questionnaire responses.
- Selected age group.
- Selected screen captures from voluntarily initiated recording sessions.
- Content display duration, scrolling and interaction information.
- Session statistics and analysis results.

Intera does not require account registration, names, telephone numbers or email addresses to use the application.

Intera does not record audio or request access to the microphone, camera, contacts, location or photo library.

## 3. Screen Recording

Depending on the iOS version, Intera uses Apple's ScreenCaptureKit technology or a ReplayKit broadcast extension to obtain screen frames during user-initiated recording sessions.

Screen recording begins only after the user provides consent and grants system authorization. Users can stop recording at any time.

Scrolling, content changes and certain interactions are detected locally on the device using image analysis technologies, including Apple Vision.

Intera does not create continuous video recording files. Selected individual screen captures are temporarily stored for subsequent analysis.

Screen captures may incidentally contain personal information visible on the screen, including notifications and private messages. Users should avoid displaying passwords, payment information, private communications or other sensitive information during recording.

## 4. Artificial Intelligence and External Processing

Intera uses the OpenAI API to identify content categories and generate personalized interest analysis results.

After recording ends and the user provides separate consent for external processing, the following information may be transmitted:

- Selected screen captures, limited to the analysis sample for individual content items. Because these captures show what was visible on the screen, they may incidentally contain personal information.
- Content display duration, scrolling or switching information, media type and interaction state such as likes or visible like state, saves, sending, opening comments or liking comments.
- Self-reported interest ratings.
- Aggregated session statistics and interest scores used to generate the report.
- Report language instructions, which may reflect the application language selected by the user.

Depending on the build configuration, requests are either transmitted through a Cloudflare Workers intermediary service and forwarded to the OpenAI API, or sent directly to the OpenAI API. In both cases encrypted HTTPS connections are used.

OpenAI and Cloudflare may process standard network technical information necessary to handle HTTPS requests, such as IP addresses.

The user's selected age group remains on the device and is not transmitted to OpenAI.

Intera does not intentionally include names, contact information or device identifiers in AI analysis request payloads. However, personal information may incidentally appear within screen captures.

Users may decline external processing and discard their recorded session.

## 5. Purpose of Data Processing

Intera processes screen captures, interaction information and questionnaire responses exclusively to provide interest analysis and generate session results.

Intera does not use this information for:

- Training or improving artificial intelligence models.
- Advertising or marketing.
- Advertising tracking.
- Selling personal information.
- Data brokerage.
- Unrelated commercial or research purposes.

Voluntary data sharing for OpenAI model training is disabled for the API project used by Intera.

## 6. Local Storage and Data Retention

Selected screen captures are temporarily stored in protected application storage on the user's device. On iOS, temporary capture transfer files are stored in an access-controlled App Group container shared only between Intera and its recording extension.

Following successful processing, Intera deletes temporary screen captures. If processing is interrupted or a technical error occurs, temporary captures may remain until the unfinished session is recovered, discarded or application data is cleared.

Questionnaire responses, selected age groups, analysis results and session history are stored locally on the user's device.

Intera does not maintain a cloud-based results archive.

Completed session archives do not retain screen captures or continuous screen recordings. They may contain analysis results, derived statistics and local analysis records.

## 7. OpenAI Data Retention

Intera uses the standard OpenAI API data retention configuration. Zero Data Retention (ZDR) is not enabled.

Under standard API policies, OpenAI may retain certain information in abuse-monitoring logs for up to 30 days. Information may be retained for longer in exceptional circumstances, including applicable legal or safety requirements.

API requests use the store: false configuration where supported.

Under OpenAI's standard API policies, API inputs and outputs are not used for model training unless the API customer explicitly opts into applicable data-sharing arrangements.

Deleting information from Intera does not automatically delete information previously transmitted to OpenAI.

For additional information:

https://developers.openai.com/api/docs/guides/your-data

## 8. Third-Party Services

Intera uses the following third-party services and technologies:

**OpenAI:** Provides external AI processing and content classification.

https://openai.com/policies/privacy-policy/

**Cloudflare:** Provides intermediary infrastructure through Cloudflare Workers for forwarding analysis requests to OpenAI. Intera's intermediary service does not intentionally maintain a persistent archive of screenshots or analysis requests. Cloudflare may process technical information according to its applicable service policies.

https://www.cloudflare.com/privacypolicy/

**Expo:** Provides application infrastructure and software update functionality. Its services may process technical information necessary to deliver updates.

https://expo.dev/privacy

External service providers may process information outside the user's country of residence.

Intera confirms that user data is shared with these providers only under applicable service terms and data-protection commitments that provide the same or equal protection of user data as described in this Privacy Policy and required by Apple's App Review Guidelines.

Intera does not include advertising networks, advertising trackers or third-party behavioral analytics SDKs.

## 9. Data Security

Intera uses protected local application storage and encrypted HTTPS connections when transmitting information for external processing.

Reasonable safeguards are used to protect information. However, no electronic storage or transmission method can guarantee absolute security.

Intera cannot guarantee that sensitive information displayed on the screen will always be excluded from selected captures.

## 10. User Choices and Privacy Rights

Users may:

- Decline screen recording.
- Stop an active recording session.
- Decline external AI processing.
- Discard unfinished sessions.
- Delete individual analysis results.
- Clear the results archive and locally stored application data.
- Contact support regarding personal information and privacy rights.

Users may withdraw consent for future optional processing by declining subsequent recording or analysis requests.

Depending on applicable law, users may also have rights to access, correct, delete, restrict or object to the processing of their personal information and lodge a complaint with a relevant data protection authority.

Requests concerning information previously processed by external service providers are subject to applicable law and the relevant provider's policies.

## 11. Children's Privacy and Age Eligibility

Intera is intended for users aged 13 years and older and is not intended for children under 13.

Eligibility for external AI processing is subject to applicable minimum digital consent ages, local data protection requirements and the terms of the relevant service provider.

Parents and legal guardians may contact us regarding the privacy or personal information of a minor using the application.

If we become aware that personal information has been processed contrary to applicable age requirements, we will take appropriate steps to address the situation.

## 12. Statistical Comparisons and Educational Research

Intera may use publicly available aggregated statistical datasets to provide educational comparisons.

Individual user results are not automatically transmitted for academic research or included in public statistical databases.

Users may voluntarily choose to share their own results.

## 13. Nature of Analysis Results

Intera's analysis results are approximate and may contain inaccuracies. They depend on displayed content, session duration and the limitations of automated analysis.

Results are intended for educational purposes and personal reflection. They do not constitute professional psychological assessment, medical advice or diagnosis.

## 14. Changes to This Privacy Policy

This Privacy Policy may be updated to reflect changes in application functionality, data processing practices, external service providers or applicable legal requirements.

The current version will be available through the privacy policy link within the application and on its App Store listing.

## 15. Contact Information

For questions regarding privacy, personal information, data deletion or the operation of Intera, please contact:

**Email:** malyshkoksenia@gmail.com

**Application creator:** Ksenia Malyshko

© 2026 Ksenia Malyshko. All rights reserved.
