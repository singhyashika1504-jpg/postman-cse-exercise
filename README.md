# Postman CSE Case Study — Payment Refund API

I onboarded the [Payment Refund API](specs/payment-refund-api-openapi.yaml) into a real Postman workspace using GitHub Actions. The Payments manager had volunteered to pilot the workflow. I used [Loan Origination](specs/loan-origination-api-openapi.yaml) for the written adaptation analysis in Section 5.

## 1. Implementation and design decisions

I kept the supplied starter because it already connected the three Postman actions. I moved the [workflow](.github/workflows/onboard-service.yml) into GitHub’s workflows directory and corrected the [local action](starter-assets/actions/onboard-service/action.yml). The starter passed the local file path as the specification URL. I mapped `spec-url` to `inputs.spec-url` and kept `spec-path` for the local file.

1. The [onboarding action](https://github.com/postman-cs/postman-api-onboarding-action/blob/v0/action.yml) coordinates the two steps below.
2. [Bootstrap](https://github.com/postman-cs/postman-bootstrap-action/tree/v0.15.3) creates or reuses the workspace, uploads the specification to Spec Hub and generates three collections.
3. [Repository sync](https://github.com/postman-cs/postman-repo-sync-action/tree/v0.14.3) uses the resource IDs to configure the environment, export files, save the mappings and set up the Smoke Monitor and CI workflow.

## 2. Run instructions

1. Enable GitHub Actions. Follow the [exercise setup instructions](https://github.com/postman-cs/cse-case-study-exercise#practical-setup-notes) to configure `POSTMAN_API_KEY` and `POSTMAN_ACCESS_TOKEN` as repository secrets. Renew the session token when it expires.
2. Set `GH_FALLBACK_TOKEN` to a fine-grained GitHub token with read and write access to Contents and Workflows for this repository. The workflow passes it directly to the action.
3. In GitHub, open **Actions → Onboard Service → Run workflow**. Select `main`, enter the values below and run the workflow. The domain and requester email are optional.

| Input | Value |
| --- | --- |
| Service project name | `yashika-payment-refund-service` |
| Raw HTTPS URL | `https://raw.githubusercontent.com/postman-cs/cse-case-study-exercise/main/specs/payment-refund-api-openapi.yaml` |
| Local specification path | `specs/payment-refund-api-openapi.yaml` |

After the run, check the workspace, specification, collections, environment and monitor in Postman. Compare the [resource mappings](.postman/resources.yaml) with the previous run.

The workflow exports YAML. I manually exported all three collections as JSON in Postman and committed [both formats](postman/collections/). The JSON files need a fresh export when the collections change.

## 3. Generated checks and their limits

| Collection | What it provides |
| --- | --- |
| Baseline | Requests for the six operations defined in the specification. |
| Smoke | Checks for a 2xx response, a response time below the configured threshold (2,000 ms by default) and a nonempty body except for HTTP 204. |
| Contract | Checks whether the response status, content type and body match the documented API contract where defined. |

The onboarding action can succeed even when its built-in tests fail.

A documented `409` response can match the contract even when a valid refund should return `201`. To verify the business outcome, Payments would need to provide a captured test payment. I would follow the refund ID to completion and verify the amount against the ledger.

The full refund example uses `amount: null`. The schema defines `amount` as an optional integer and says to omit it for a full refund. I would confirm the intended input with Payments before using that example in a test.

## 4. Validation and troubleshooting

- **Onboarding and account limits.** [Run #3](https://github.com/singhyashika1504-jpg/postman-cse-exercise/actions/runs/50901350440) succeeded. I verified the workspace, Payment Refund specification, three collections, one `prod` environment and a Smoke Monitor. I used a Solo Trial. The exercise specifies an Enterprise trial, so Enterprise-specific features remain unverified.

- **GitHub permissions.** GitHub rejected the initial push because the default token could not write the generated workflow file. I switched to the repository token described in Section 2.

- **Reruns.** I found duplicates in the earlier workspace after several attempts. I switched to a new workspace and kept its resource mappings. All six IDs matched across the two mappings I compared — one workspace, one specification, three collections and one environment. The actions can reuse those IDs on a rerun.

- **Environment.** The initial `baseUrl` was blank. I set `env-runtime-urls-json` to `{"prod":"https://api.payments.example.com/v2"}` in the local action. After the rerun, Postman displayed a populated value. The specification uses an example host. I did not verify a live refund.

- **Monitoring.** Before the URL change, the paused monitor showed one run with 18 failed tests and 6 errors. I have not verified the cause or the result after the change.

- **Generated CI.** GitHub rejected [CI run #4](https://github.com/singhyashika1504-jpg/postman-cse-exercise/actions/runs/50901564271) before tests started. The condition on line 43 of the [generated workflow](.github/workflows/ci.yml) referenced a secret directly. Regeneration overwrote my manual edit. The issue remains open. The generator should follow [GitHub’s guidance](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) and check a job-level environment variable in the condition.

## 5. Adaptation analysis for Loan Origination

I reviewed the Lending specification without running a second onboarding workflow.

### What stays the same

Both services use OpenAPI 3.0.3. Lending can reuse the same workspace setup, collection generation and repository synchronisation steps.

### What changes

Use a Lending project name, the [raw Lending specification](https://raw.githubusercontent.com/postman-cs/cse-case-study-exercise/main/specs/loan-origination-api-openapi.yaml) and the local path `specs/loan-origination-api-openapi.yaml`. Keep Lending’s resource IDs separate from Payments.

| Area | Payment Refund | Loan Origination |
| --- | --- | --- |
| Hosting | Lambda behind API Gateway | ECS behind an Application Load Balancer |
| Environments | The pilot configured only prod | Replace the Payments URL mapping with approved development, staging and production URLs. Pass the environment names through `environments-json`. |
| Authentication | OAuth 2.0 or JWT | The description mentions mutual TLS and JWT. The security scheme declares only JWT. Confirm which connections require client certificates. |

Submitting a loan application starts underwriting. A separate underwriting request can return `202` when the evaluation is queued.

To check the final decision, I would retrieve the application by ID and compare the result with Lending QA’s expected outcome. Testing document uploads also requires a sample file and its document type.

## 6. Customer platform requirements

The platform team would need to confirm service URLs, network access from CI runners and monitors, authentication requirements, certificate management and repository permissions.

For teams using GitLab CI, I would work with DevOps to map the same steps into their existing pipeline.

Payments and Lending would need to confirm the specifications, supply test data and define the expected business outcomes.

## 7. AI assistance disclosure

I used ChatGPT to review the specifications and troubleshoot errors. It suggested configuration changes and drafted the README, Lending analysis and presentation.

I configured GitHub and Postman, applied the changes, ran the workflow, compared resource IDs and exported the collections.