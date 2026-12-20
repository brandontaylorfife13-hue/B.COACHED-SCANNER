# B.COACHED-SCANNER
B.COACHED


## Free 3D exercise demonstrations

B.COACHED can display looping 3D exercise clips from [CrossFitOS](https://crossfitos.com/exercise-api). The app calls the existing Cloudflare Worker, which keeps the CrossFitOS API key server-side and checks the signed-in Firebase account before proxying exercise searches and media details.

To enable the feature:

1. Create a free account and API key at https://crossfitos.com/developers.
2. From the `cloudflare-push` directory, run `npx wrangler secret put CROSSFITOS_API_KEY` and paste the key when prompted.
3. Deploy the updated Worker with `npx wrangler deploy`.
4. The Worker must retain the existing `FIREBASE_SERVICE_ACCOUNT_JSON` secret and `PHOTO_BUCKET` binding.

The ? controls appear beside exercises in the coach programme editor, client workout logger and saved workout calendar history. Animations are fetched on demand rather than copied or cached as a local library. CrossFitOS clips are CC BY-SA 4.0; the popup includes attribution and a link to the source exercise. The free API is subject to CrossFitOS fair-use limits and availability.
