# product-A

Product A root repository defining team access (`teams.yaml`) and associated component repositories.

## Component Repositories

- [product-A-comp-01](https://github.com/CycloTestOrg/product-A-comp-01)
- [product-A-comp-02](https://github.com/CycloTestOrg/product-A-comp-02)

## Teams

Team hierarchy (`team-product-A` with nested `team-product-A-viewers`, `team-product-A-users`, and `team-product-A-admins`) and repository permissions across `product-A` and its component repositories are managed by Terraform via [`.github/workflows/teams.yml`](./.github/workflows/teams.yml) using [`teams.yaml`](./teams.yaml).
