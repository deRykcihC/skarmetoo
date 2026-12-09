# Privacy Policy for Skarmetoo

**Effective date** December 9, 2026

Skarmetoo is developed and operated by Deryk. This policy explains how Skarmetoo handles information when you use its on-device tools, Cloud Chat, cloud search and indexing, or the Shop. Feature availability may vary by app version.

## On-device features

Skarmetoo requests access to the images you make available through Android so it can organize and analyze them. When you use on-device analysis, search, or image similarity, Skarmetoo processes those images on your device. The app may save analysis results, tags, notes, and search indexes in its local storage.

## Cloud Chat, search, and indexing

When you use Cloud Chat, Skarmetoo sends your question and relevant conversation context to its backend to generate a response. If you attach images or ask Chat to review images found through local search, Skarmetoo may send selected images or thumbnails. If cloud image screening is active, a cloud decision service may receive candidate thumbnails and relevant context to help determine which images Chat should review.

Before sending images or thumbnails for Cloud Chat review, Skarmetoo shows a confirmation card with previews. You can approve the transfer or approve it and skip further Cloud Chat image confirmations until midnight on your device.

Cloud indexing sends selected images to an embedding provider to create or update a search index. Cloud search may send search queries to that provider. If you enable background cloud indexing, the app may automatically send eligible new images from your selected folders.

When you enable web search in Chat, relevant queries may be sent to a search provider. If you use reverse image search, the selected image may also be sent to the search provider.

## Cloud image uploads and retention

For Cloud Chat requests involving images, Skarmetoo may upload selected images or thumbnails to **Vercel Blob** or **Supabase Storage**, depending on which storage service is in use. The backend retrieves these files as needed to process your request.

Skarmetoo attempts to delete uploaded images when a Chat request finishes or stops. If the phone loses its connection before it can send a cleanup request, the app can retry the deletion after reconnecting. A daily server cleanup also attempts to remove remaining tracked uploads after their upload links expire. Interrupted or failed cleanup can leave files in storage until a later cleanup run. If a later request needs an image again, Skarmetoo may locate and re-upload it as needed.

If you delete a chat or remove an image from your phone, any copy already uploaded to cloud storage follows the cleanup process described above.

**Do not upload images that contain information that can identify you or someone else**, such as recognizable faces, names, addresses, identity documents, or payment details. Remove identifying information before uploading, or use on-device features for those images.

## Batch cloud indexing

When you use batch cloud indexing, Skarmetoo sends selected images to **DeepInfra** in a batch input file. DeepInfra processes the file and generates search embeddings that Skarmetoo can retrieve later.

Skarmetoo requests deletion of the uploaded image file when its backend detects that the batch has finished, failed, expired, or been canceled. The backend checks queued batches during daily cleanup, even if your device is offline. Skarmetoo also sets a **48-hour expiry from upload** on new batch input files as a fallback. Files uploaded before this change follow the expiry settings in effect when they were uploaded.

Skarmetoo configures a separate **seven-day expiry** for batch results and error files so the app has time to retrieve the results. DeepInfra stores these batch files separately from the Cloud Chat uploads in Vercel Blob and Supabase Storage. [DeepInfra’s terms](https://deepinfra.com/terms)

## Google sign-in, credits, and purchases

When you sign in with Google, Skarmetoo uses Firebase Authentication and receives account information such as your email address and account identifier. We use this information to link your account to its credit balance, service permissions, and usage records. These records may include request counts, model usage, provider costs, and credits used.

When checkout is available, Google Play processes Shop payments. Skarmetoo uses information such as the product ID, purchase token, and purchase status to verify the transaction, link it to your signed-in account, and apply the corresponding credits.

## Service providers

Depending on the features and models you use, Skarmetoo may share information with:

- **Google and Firebase** for sign-in, and **Google Play** for billing and purchase verification.
- **Vercel** for backend requests, **Vercel Blob or Supabase Storage** for image uploads, and **Upstash Redis** for temporary Cloud Chat request data, account balances, and usage records.
- **OpenRouter and its routed model providers**, **NVIDIA**, and **DeepInfra** for model requests or embeddings, where available.
- **Search providers**, including **Keenable** and **Serper**, and the image search service used for reverse image lookups.

Providers receive information needed to perform the relevant service. Their logging and retention practices may vary by service, model, and route.

## Feedback and support

When you submit feedback in the app, Skarmetoo sends your feedback category, message, app version, Android version, and any reply email you provide to its Vercel backend. Resend delivers the report to our support inbox. We use this information to review feedback, investigate issues, and reply if you provided an email address.

We retain feedback in our support inbox as needed to investigate the issue and respond. To ask about a feedback report or request its deletion, use the privacy contact below.

## Local and account data retention

Skarmetoo may store saved chats and thumbnails on your device. You can remove this data through Android’s app storage settings. Clearing local app data and deleting your Cloud account are separate actions.

Temporary Cloud Chat request records in Upstash Redis expire **one hour after they are last saved**. Each time the backend saves an update to a request, the one-hour timer restarts. Local chat history, cloud image uploads, and account records follow the retention practices described in their respective sections.

We retain your Cloud account and its associated credit, usage, and purchase grant records for account administration, billing, and support. We retain these records until we process a request to delete your account.

## Account deletion

You can request permanent deletion of your Skarmetoo account in a web browser, including after you uninstall the app. Open the [Skarmetoo account deletion page](https://skarmetoo-agent.vercel.app/delete-account.html) and sign in with the same Google account you used in Skarmetoo.

You can also open the deletion page from the app. While signed in, go to **Settings → Model preferences → Cloud** and tap the account deletion icon next to **Sign out**.

On the deletion page, review the account email and balances. Type **DELETE** and confirm to request permanent deletion. Confirmation ends your Cloud access and queues your request for scheduled cleanup.

### Data in systems Skarmetoo manages

Cleanup removes your Skarmetoo sign-in record from Firebase Authentication, along with the credits, service permissions, usage records, and purchase grant records Skarmetoo holds in Upstash Redis. It also removes remaining Cloud Chat uploads tracked to your account in Vercel Blob or Supabase Storage.

### Data held by service providers

AI, search, and indexing providers may retain copies of information they received to process your requests. Deleting data from Skarmetoo’s systems leaves copies held by those providers subject to their retention practices and any agreements we have with them. DeepInfra batch files follow the cleanup and expiry process described under **Batch cloud indexing**. You can contact us using the details below if you have questions about provider-held data related to a deletion request.

Your personal Google account and Google Play order records are managed separately by Google. If you have an active subscription, cancel it in [Google Play subscriptions](https://play.google.com/store/account/subscriptions). You can clear saved chats and other local app data through Android’s app storage settings.

## Security and children’s privacy

Skarmetoo uses HTTPS to encrypt data in transit between the app and its cloud backend. When you request account deletion through the website, we verify your Google sign-in through Firebase Authentication and use the verified account information to identify the Skarmetoo account to delete.

Skarmetoo is intended for users aged 13 and older. If you believe a child under 13 has provided personal information through Skarmetoo, please contact us so we can review the report.

## Changes and contact

We will post updates to this policy on this page and revise the effective date. If you have questions about how Skarmetoo handles your data or need help with a privacy request, contact Deryk at **wjihong212@gmail.com**.
