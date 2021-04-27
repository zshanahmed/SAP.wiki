Reference: 
1. https://docs.microsoft.com/en-in/azure/storage/common/storage-account-create?tabs=azure-cli
2. https://docs.microsoft.com/en-us/azure/storage/blobs/anonymous-read-access-configure?tabs=azure-cli

Install az if not already using `brew update && brew install azure-cli`

az login

az group create \
    --name storage-resource-group \
    --location westus

az storage account create \
    --name sepibafiles \
    --resource-group storage-resource-group \
    --location westus \
    --sku Standard_RAGRS \
    --kind StorageV2 \
    --allow-blob-public-access true

Retrieve the storage account key as stated in the following link. Will need in the following step 
https://docs.microsoft.com/en-in/azure/storage/blobs/storage-quickstart-blobs-python#copy-your-credentials-from-the-azure-portal

az storage container create \
    --name sepibacontainer \
    --account-name sepibafiles \
    --resource-group storage-resource-group
    --public-access blobs \
    --account-key <storage-account-key> \
    --auth-mode key

az storage container set-permission \
    --name sepibacontainer \
    --account-name sepibafiles \
    --public-access container \
    --account-key <storage-account-key> \
    --auth-mode key
