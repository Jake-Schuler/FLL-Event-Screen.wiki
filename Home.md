# Welcome to the FLL Event Screen wiki!
This wiki describes how to install and use the FLL Event Screen software.

# Prerequisites
- [Google Sheet in the format of this file](https://github.com/Jake-Schuler/FLL-Event-Screen/blob/main/misc/example.csv) shared with a Google Service Account
- [Google Service Account](https://github.com/Jake-Schuler/FLL-Event-Screen/wiki/How-to-create-a-Google-Service-Account) with viewer access to Google Sheet

# Installation
1. Download the latest version of the Event Screen from the [Releases page](https://github.com/Jake-Schuler/FLL-Event-Screen/releases)
2. Extract the file into an empty directory
3. Add the Google Service Account credentials into directory named `credentials.json`
4. Copy this [`.env`](https://github.com/Jake-Schuler/FLL-Event-Screen/blob/main/misc/example.env) file into your directory but edit for your event
5. Place your logo into a folder named static and the logo should be named logo.png
6. Run the program and go to [localhost:8080](http://localhost:8080) for the control page and [localhost:8080/screen](http://localhost:8080/screen) for the alpha channel screen