1. Go to the Google Cloud Console
2. Create a new project
3. Go to APIs & Services > Library, search for “Google Sheets API”, and enable it
4. Then go to APIs & Services > Credentials > Create Credentials > Service Account
5. Once your Service account is created, click it email, later go to “Keys” > Add key > Create new key and download config.json
6. Download the JSON key (put this in `credentials.json`)
7. Share your Google Sheet with the service account email (something like [service-account@your-project.iam.gserviceaccount.com](mailto:service-account@your-project.iam.gserviceaccount.com))