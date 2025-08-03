> [!WARNING]
This feature is not officially supported. Issues will be closed immediately.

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
1. Expose the public key with http. You can use a small server I made for this purpose: [pipeline-runner-oidc-server](https://github.com/RogueConsultingDev/pipeline-runner-oidc-server). To run it with docker:
    ```sh
    # Use public key and issuer from `pipeline-runner oidc-config`
    docker run -e OIDC_SERVER_PUBLIC_KEY=<public-key> -e OIDC_SERVER_ISSUER=<issuer> rogueconsulting/pipeline-runner-oidc-server:1.0.0
    ```