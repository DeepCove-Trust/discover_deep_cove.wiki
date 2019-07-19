# Data Sync Flow

- User taps the 'Check for Updates' button to initiate sync (this will be set to automatically happen upon first time opening the app as well)

- Application requests content versions from the CMS. The CMS returns two version numbers, one for the database content, and one for the media files.

- Application compares its version numbers with those of the CMS. 
  - If a newer database is available:
    - The application requests the database data from the CMS
    - The CMS returns the data as JSON
    - The application requests sha256 checksum from the CMS
    - The application compares the checksum with a checksum it generates with the received data
    - If checksums do not match, user gets an error, and is told to try again later (not ideal - app should retry)
  - If newer media files are available:
    - The application requests the zip file from the CMS
    - The application requests sha256 checksum from the CMS
    - The application compares the supplied checksum with one that it generates on the downloaded zip file
    - If checksums do not match, user gets an error, and is told to try again later

- After the application has downloaded and tested integrity of all required data:
  - The application will replace its database data with the new data EXCEPT activities and quizzes will ONLY be replaced if they have a more recent 'lastModified' date. This means that user inputs/score will be retained where appropriate)
  - The application will delete its old resources folder, and extract the new zip file in its place.

- The user gets a success message and can continue using the app.


***
## Issues with current method

- Presumably the downloads happen via TCP - does this mean all this integrity testing is redundant?

- If the admins update one photo on the CMS, the app will redownload the entire zip file. By my estimates, this download could take between 2 - 5 minutes to complete. Potential solutions:
  - CMS sends JSON data containing the details of all media files, app can then either request a zip file of everything, OR it can pick and choose which files it needs - the CMS can then send these individually or package them into a made-to-order zip file.
  
- Zipping images might not actually save space, due to image compression .. .. .. if we scrap zip files, and just send files one by one, while it might increase http overheads, it WOULD allow us to give progress indications to the user.







