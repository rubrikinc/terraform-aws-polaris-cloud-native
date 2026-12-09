# Changelog

## Unreleased
* Support AWS accounts using multiple roles by passing the AWS account ID (`native_id`) to the artifacts and permissions
  data sources. Requires the RSC (Polaris) provider v1.13.0 or later.
* Read trust policies from the RSC cloud account so that all role keys are supported. On upgrade, Terraform removes
  the standalone trust policy resources from state without deleting any trust policies in RSC.
* Shorten IAM name prefixes that exceed the AWS limit, and register the roles with RSC after attaching their policies.
* Return `null` for `aws_iam_cross_account_role_arn` when there is no legacy `CROSSACCOUNT` role, and expose all IAM
  role ARNs by RSC role key in the new `aws_iam_role_arns` output.

## v0.5.3
* Fix the Module tag in the basic example.
* Change the type of the `aws_regions` variable from `list(string)` to `set(string)`.
* Fix a bug where two RSC policies sharing a name within the same role artifact caused a Terraform duplicate-key
  error. Colliding policies are now suffixed with a short hash of the policy body.

## v0.5.2
* Update changelog.

## v0.5.1
* Make use of the `permissions` field in the `polaris_aws_cnp_account_attachments` resource to trigger an update of the
  resource whenever the permissions changes. This update will move the RSC cloud account from the missing permissions
  state. See the RSC (polaris) provider [upgrade guide](https://registry.terraform.io/providers/rubrikinc/polaris/latest/docs/guides/upgrade_guide_v1.0.0#new-permissions-field)
  for additional information.

## v0.5.0
* Relax the AWS provider version constraint to `>=5.26.0`.
* Relax the RSC (Polaris) provider version constraint to `>=1.0.0`.
* Remove the AWS and RSC (Polaris) provider blocks from the module. These must now be provided in the Terraform root
  module.
* Add module usage examples.
* Mark the `aws_profile` and `rsc_credentials` variables as deprecated. They are no longer used by the module and have
  no replacements.
* Add `aws_iam_role_type` input variable to support different ways to attach policies to the IAM roles created.
  Possible values are `legacy`, `inline` and `managed`. Defaults to `managed`. `legacy` should only be used for
  backwards compatibility with previously onboarded AWS accounts.
* Add support for specifying additional tags to the resources being created in AWS.
