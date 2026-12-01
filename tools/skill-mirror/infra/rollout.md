# Skill mirror rollout checklist

The November 30 review recorded NXDOMAIN for the planned public hostname and a
[refresh run](https://github.com/LightHeart-Ventures/aish/actions/runs/46373606208)
that skipped publication because R2 was unconfigured. Projects confirmed the
three pull requests below had merged and had no observed deployment evidence.

The [hosting decision](README.md#provider-decision-aws-s3--cloudfront) records
the operator’s September 30 approval of AWS S3 and CloudFront. Use that
decision for an AWS rollout once the operator confirms the hosted mirror is
still wanted. If the operator retires it, review cancellation of the three
items and remove the hosted endpoint from client guidance and scheduled refresh.

## Before applying Terraform

- [ ] **Static hosting and raw fetch
  (#861)](https://github.com/LightHeart-Ventures/aish/pull/861). Align the
  [nightly refresh](../../../.github/workflows/skill-mirror-refresh.yml) with
  the [S3 publish contract](publish.md). The current job copies to an R2
  `live/` prefix, while CloudFront reads bucket-root keys. Use a
  repository-scoped GitHub Actions OIDC role for S3 and CloudFront. Publish
  extensionless raw objects before switching the index. Verify the staged
  index and its referenced raw objects, then invalidate the CDN cache.
- [ ] **Edge search (#859)](https://github.com/LightHeart-Ventures/aish/pull/859).
  Point the [search IAM policy](search_function.tf) at the declared mirror
  bucket and register the search cache behavior and qualified Lambda version
  in the [CloudFront distribution](cloudfront.tf). Attach the
  [WAF web ACL](guardrails.tf) to the distribution so the search rate-limit
  rule takes effect. Validate the combined Terraform module and review the
  plan, including the Lambda runtime and region.
- [ ] **GitHub ingest (#862)](https://github.com/LightHeart-Ventures/aish/pull/862).
  The [allowlist](../allowlist.toml) contains two shorthand seeds and two
  explicit repo entries. Review additions against the 50–100 source target
  recorded in the sweep. Verify each source contains usable skills and permits
  verbatim redistribution. Run ingest and generation over the reviewed list
  and record the repository and catalog row counts before enabling publishing.

## First publish and live evidence

1. Apply the reviewed Terraform plan and wait for the certificate, distribution
   and DNS. Confirm the origin stays private.
2. Establish a verifiable first-publish baseline. The
   [shrink guard](../src/guard.rs) treats an HTTP 404 as an absent index and
   fails closed on DNS errors or access errors. Verify how a missing key is
   surfaced through the private origin. If needed, initialize a new bucket
   with an empty JSON array at `index.json` using a conditional write that
   succeeds only when the key is absent, then verify it through CloudFront.
3. Run the refresh and verify the live index includes a known published skill.
   Run [the raw smoke check](scripts/smoke.sh) with `SKILL` set to that
   skill. Record the HTTPS result, content type and unknown-skill status.
4. Verify search against the published catalog. A known query should return
   its expected result. A query with no matches must return HTTP 200 with
   `[]`. Use a query with enough matching rows to verify the clamp at 100
   when the requested limit exceeds 100. Run the controlled
   [WAF smoke check](scripts/guardrail-smoke.sh) with `--include-rate-limit`
   to verify HTTP 429, `Retry-After` and the absence of
   `x-vercel-mitigated`.
5. Record the publish run and smoke results on the originating items before
   marking their deployment criteria complete.
