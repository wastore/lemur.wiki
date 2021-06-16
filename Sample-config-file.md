num_threads=128
az_storage_account="myaccount"
az_blob_ep_url="https://myaccount.blob.core.windows.net/"
az_dfs_ep_url=""
az_kv_url="https://azure-kv.vault.azure.net/"
az_kv_secret_name="kvsecret"
region="eastus2"
bandwidth=0
exportprefix="dir1/dir2"
archive "archive1" {
    id=1
    num_threads=128
    root=""
    compression="off"
    container="import"
    region="eastus2"
}