[![Actions Status](https://github.com/konradmalik/infra/actions/workflows/main.yml/badge.svg)](https://github.com/konradmalik/infra/actions)

# Personal infrastructure

## Cloud

Just my personal terraform.

## Requirements

- backblaze b2 application key, see `.env.example`
    - terraform state is also in b2, so the same key has to be exported as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
