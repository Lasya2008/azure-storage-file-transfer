# Azure Storage File Transfer Automation

## Objective

Automate secure file uploads to Azure Blob Storage.

## Tools Used

- Azure Storage Account

- Azure CLI

- Bash scripting

## Steps Performed

1. Created Azure Storage Account

2. Created Blob Container

3. Generated SAS Token

4. Uploaded files using Azure CLI

## Sample Command

```bash

az storage blob upload \

  --account-name mystorageaccount \

  --container-name files \

  --name sample.txt \

  --file sample.txt
