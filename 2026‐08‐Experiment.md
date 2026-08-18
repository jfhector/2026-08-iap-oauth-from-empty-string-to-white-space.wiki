GIVEN that I've enabled the IAP API in the GCP UI for for project `proto-iap-oauth-2026-08-18`
    <img width="800" alt="image" src="https://github.com/user-attachments/assets/e71e8cb6-9c5f-4ee2-be4d-4782b224dbed" />

AND GIVEN that I've successfully Terraform applied this:

```
resource "google_compute_backend_service" "default" {
  name                  = "proto-2026-08-18"
  project               = var.project_id
  load_balancing_scheme = "EXTERNAL_MANAGED"
  log_config {
    enable      = true
    sample_rate = 1.0
  }
  
  #  No 'backend' subblock for the purpose of this prototype, as it's optional

  iap {
    enabled              = true
    oauth2_client_id     = "" # Matching the values in US-Live as of 2026-08-18
    oauth2_client_secret = ""
  }
}
```

THEN  I can see:

- In GCP, on the proto-DATE backend service, IAP is enabled with default access policy
    <img width="800" alt="image" src="https://github.com/user-attachments/assets/b104364b-a51c-476f-a777-5aa76a554d2f" />

- In GCP, the IAP page, things look good ...
    <img width="800" alt="image" src="https://github.com/user-attachments/assets/891736a2-3d91-4f6a-b428-a0de02a2bde2" />

    ... Other than the fact that there are no services listed (unlike in our real prac-portal projects, where the prac-portal cloudrun instance is listed).
        - I think that's because I didn't set up a backend, and I think it's not needed for the purpose of this experiment.

- Running `gcloudpersonal compute backend-services describe proto-2026-08-18 --global --project proto-iap-oauth-2026-08-18 --format="yaml(iap)"` shows:
    ```
    iap:
      enabled: true
      oauth2ClientId: ''
      oauth2ClientSecretSha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`
    ```

    where `oauth2ClientSecretSha256` is the hash256 of an empty string.

- Running `gcloudpersonal iap oauth-brands list --project=proto-iap-oauth-2026-08-18` shows
    ```
    WARNING: This command is deprecated and will be non-functional after the IAP OAuth Admin APIs are turned down. Jan 19, 2026: Google will discontinue support for the IAP OAuth Admin APIs. New projects will not be able to use these APIs. March 19, 2026: The IAP OAuth Admin APIs will be permanently shut down. Access to this feature will no longer be available.

    ERROR: (gcloud.iap.oauth-brands.list) INVALID_ARGUMENT: Project must belong to an organization.
    ```
