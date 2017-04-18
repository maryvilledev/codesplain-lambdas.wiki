## Deploying
To change the API Gateway in prod:
1. Open the API Gateway Console in US-West 2 (Oregon)
2. Click on `Custom Domain Names`
3. Choose `Edit` under `api.codesplain.io`
4. Change the Destination for the `prod` path to the new version of the API `v*.*` and the stage to `prod`
5. Save

(You might have to refresh a few times, this interface is unreliable)