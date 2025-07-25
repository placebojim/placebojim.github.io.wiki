Sail Data is a record of your journeys or races fed by NMEA 0183 data from your instruments including nearby vessels or competitors via AIS.

<img width="600" height="300" alt="image"  src="https://github.com/user-attachments/assets/b85527b3-852f-4085-b847-11d5756a82de" />
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/3e0f582e-ac6f-4baf-af16-aaab4da9e14d" />

## Aquiring NMEA 0183 data
You will need an NMEA 0183 format text file from your instruments. There are a couple of options 
- Many instrument packages will stream NMEA0183 out over wifi.
- Various yacht multiplexors exist that take wired data and stream over wifi for example Digital Yacht
- You may be able to use something like [NMEA tools](https://play.google.com/store/apps/details?id=com.peterhohsy.nmeatools&hl=en_NZ&pli=1) to connect to and save this stream
- OpenCPN can receive NMEA wifi data and the OpenCPN plugin Voyage Data Recorder will save a text file of NMEA 0183 sentences [OpenCPN Doc](https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:manual_basic:quick_start_guide:connect_to:wifi_network)

## Loading instrument data into Sail Data
- First you will need to log into google drive either using the button or automatic prompt.
- Import a file of data you have collected 
<img width="300" height="80" alt="image" src="https://github.com/user-attachments/assets/91066182-73a6-4c86-b6be-602d20ef587b" />

- A folder called __SailData__ will be created in the root of your Google Drive
- The raw NMEA data will be automatically saved to your google drive in <pre>__SailData__</pre>/Tracks
- Remove any non useful vessels tracks (aquired from AIS) and click `Save As` icon button this will create a smaller file to view

<img width="420" height="320" alt="image" src="https://github.com/user-attachments/assets/ea32c3db-eae9-4b04-899f-38aea1cd9164" />

## Annotating tracks / races
Once you have loaded a file and save it using `Save As` you can begin to do things like
- Change your vessel name
- Set the start point of your race / journey to hide the start period
- Annotate legs with what sails, settings you had. These annotations drive the polar screen.
- Add some notes
<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/74d85dec-ef36-458c-b0fb-2e11802a82fb" />
