[Using the Google Cloud SDK installer](https://cloud.google.com/sdk/docs/downloads-interactive)

On **Linux** & **macOS**:

```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
gcloud init
```

On **Windows**:

1. Download [google-cloud-sdk.zip](https://dl.google.com/dl/cloudsdk/channels/rapid/google-cloud-sdk.zip) and extract its contents. (Right click on the downloaded file and select Extract All.)

2. Launch the **google-cloud-sdk\install.bat** script and follow the installation prompts.

3. When the installation finishes, restart the command prompt (cmd.exe).

4. Run gcloud init:

```powershell
C:\> gcloud init
```