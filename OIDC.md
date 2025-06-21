:warning: This feature is not officially supported yet. Issues will be closed. :warning:

Steps to use OIDC
1. Enable the feature flag:
    ```sh
    export PIPELINE_RUNNER_OIDC_ENABLED=1
    ```
1. Set the issuer. This must be a valid URL, where the public key will be exposed
    ```sh
    export PIPELINE_RUNNER_OIDC_ISSUER=https://<some-host-you-control>
    ```
1. Generate OIDC key and show config
    ```sh
    pipeline-runner oidc-config
    ```
1. Expose the public key with http. You can use a small server I made for this purpose: `rogueconsulting/pipeline-runner-oidc-server:20250613-134937-9a68abc`. You will need to give it 2 env vars: `OIDC_SERVER_ISSUER` and `OIDC_SERVER_PUBLIC_KEY`. They should match the issuer and public key that were output by `pipeline-runner oidc-config`. That container must be running and publicly accessible on the web for this to work.
1. Create an OIDC entity provider with the issuer and audience from `pipeline-runner oidc-config` in your cloud provider.
