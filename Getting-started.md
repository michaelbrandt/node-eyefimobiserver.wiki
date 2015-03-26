As long a there is no nom package for this project you do have to do the following steps:

**Step 1: Setup node.js**

Install node.js for your platform. You find instructions under https://nodejs.org/download/

**Step 2: Install necessary modules**

a) Open the Terminal and change the directory to the downloaded folder via "cd /the/downloaded/folder/".

b) Install every module via "npm install modulename --save". The following modules are required:
- express
- tar
- xml2js
- body-parser
- multer
- serve-static
- socket.io
- iconv-lite
- MD5
- buffer
- randomstring

**Step 3: Start Server**

Start server via "node server.js"

**Step 4: Start Client**

Open browser on http://127.0.0.1:59278

**Step 5: Check Wifi**
Check if the machine which is running the Eye-Fi Server is connected to the Eye-Fi Mobi SD Card hotspot via WLAN. The wifi key for your Eye-Fi SD is the ten-digit Code on the enclosed orange card with the activation instructions. The wifi hotspot will only be created if new pictures are taken and closes after some time of inactivity.