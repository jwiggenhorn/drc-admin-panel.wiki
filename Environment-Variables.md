## Introduction
There are nine different environment variables that need to be set to run the DRC Admin Panel. This article provides a description of each one as well as instructions for how to set their values.

By the end of this guide your .env.local file should look something like this:

### Example .env.local
```
MONGODB_URI="mongodb://localhost:27017/drc"
NEXTAUTH_SECRET=secret
NEXTAUTH_URL=http://localhost:3000/
PROJECT_ID=your-project-id
GOOGLE_CLIENT_ID=123456789-q1w2e3r4t5y6u7i8o9p.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=ABCDEF-ghijk-1lmnop2qrstu3v4wxyz
CLIENT_EMAIL=service-account-user@your-project-id.iam.gserviceaccount.com
BUCKET_NAME=bucket-name
PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nreallyLongBase64encodedString\n-----END PRIVATE KEY-----\n"
```

### Environment Variables

#### MONGODB_URI

This is the [connection string](https://www.mongodb.com/docs/manual/reference/connection-string/) to your MongoDB database. If you installed [MongoDB Community Edition](https://www.mongodb.com/docs/manual/administration/install-community/) following the instructions [here](https://github.com/jwiggenhorn/drc-admin-panel#getting-started), you can simply use the connection string `"mongodb://localhost:27017/drc"`, where drc is the name of the database. Note that if the database does not exist it will be created automatically.

The deployed DRC Admin Panel at drc-admin-panel.vercel.app is connected to a MongoDB Atlas database.

#### NEXTAUTH_SECRET

See https://next-auth.js.org/configuration/options#nextauth_secret

Simply put, this can be anything you want. For local development it does not really matter. For production/deployment you should generate a strong password using something like [this](https://randomkeygen.com/).

#### NEXTAUTH_URL

See https://next-auth.js.org/configuration/options#nextauth_url

For local development this will just be http://localhost:3000/

#### PROJECT_ID, GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET

GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET are used to authenticate users via their Google accounts, and PROJECT_ID is used for Google Cloud Storage (which you will set up later) to store mp3 files. To set these up, first navigate to https://console.developers.google.com/apis/credentials and sign in with your Google account. You will need to create a project if this is your first time. The project name can be whatever you want but note the 'Project ID' - this is what you will use for the value of PROJECT_ID.

Once your project is created, go to 'CREATE CREDENTIALS' -> 'OAuth client ID'

![image](https://user-images.githubusercontent.com/56703347/200133713-88ccab70-54b9-4b49-9999-6495ce7de9e2.png)
 
Click 'CONFIGURE CONSENT SCREEN' then select 'External' and continue. On this next page you can just fill out the required fields 'App name', 'User support email', and 'Developer contact information'. You can SAVE AND CONTINUE past the 'Scopes' and 'Test users' screens, then 'BACK TO DASHBOARD'.

Navigate back to 'Credentials' on the sidebar and go to 'CREATE CREDENTIALS' -> 'OAuth client ID' again. Select 'Web application' for the 'Application type', then scroll down and click 'ADD URI' under 'Authorized redirect URIs' and paste the following link: http://localhost/api/auth/callback/google

![image](https://user-images.githubusercontent.com/56703347/200134060-319612bc-404f-412f-934d-5d9f1bba44ef.png)

Click 'CREATE' and you should see a confirmation pop-up containing both 'Your Client ID' and 'Your Client Secret'. These will be the values you use for GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET respectively.

#### CLIENT_EMAIL

This is the email address of the service account that will be used for accessing Google Cloud Storage.

To create this service account, navigate back to https://console.developers.google.com/apis/credentials and this time go to 'CREATE CREDENTIALS' -> 'Service account'

![image](https://user-images.githubusercontent.com/56703347/200134651-7d73e480-0749-42c6-948c-a055cfd0f435.png)

Fill out the 'Service account ID' field then click 'CREATE AND CONTINUE'. Click 'Select a role', search for 'Storage Object Admin' and select it.

![image](https://user-images.githubusercontent.com/56703347/200134743-a4ce2562-afbb-4cb0-9c83-21665ba684fd.png)

Click 'CONTINUE' then click 'DONE'. It will take you back to the 'Credentials' screen and you will see your newly created service account. The service account email address is the what you will use for the value of CLIENT_EMAIL.

![image](https://user-images.githubusercontent.com/56703347/200134800-bb7bb6c4-5750-4cf3-a003-108b420ce621.png)

#### PRIVATE_KEY

This is the private key associated with the service account used for accessing Google Cloud Storage.

Click your newly created service account then select the 'KEYS' tab. Next hover over 'ADD KEY' and select 'Create new key'.

![image](https://user-images.githubusercontent.com/56703347/200135130-94a5ea9d-4b6d-430c-bb1d-b99eaea1ecbd.png)

Use the recommended JSON Key type and click 'CREATE'. This will automatically download a .json file. Open this file up in a text editor and you will see several fields including "private_key". The value of this field is what you will use for the value of PRIVATE_KEY.

#### BUCKET_NAME

The BUCKET_NAME is the name of the Google Cloud Storage Bucket that will be used for storing mp3 files. 

To create a Bucket first navigate to https://console.cloud.google.com/storage. You will need to sign up for a free trial but do not fret, it is actually 100% free forever unless you upgrade to a paid account. 

Click 'CREATE', give your bucket a name and 'CONTINUE'. You can 'CONTINUE' past 'Choose where to store your data' and 'Choose a default storage class for your data' - the default settings should be fine. Once you get to 'Choose how to control access to objects' you will need to uncheck 'Prevent public access'.

![image](https://user-images.githubusercontent.com/56703347/200135399-6f5e93ca-df29-431f-8998-6b167de51853.png)

Click 'CONTINUE' again then click 'CREATE'. The bucket name you chose earlier is what you will use for the value of BUCKET_NAME.