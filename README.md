This is a vue/fastapi webapp that scrapes data from a crypto website.
The backend gets the data in raw html off the crypto site and then parses it into a useable format for my frontend.
The front end makes a request to the fastapi server to get the data and display it in a table on the screen

## TO RUN LOCALLY
You have to run the backend and frontend seperately currently.

## FRONT END
CD into crypto-vue and do an npm install

After which you should be able to just run "npm run dev" that will run vite in dev mode

NOTE: IF your backend server isnt running properly (or at all) the page will only have the "Refresh Crypto Data" button on the screen

## BACKEND
CD into backend and do a pip install requirements.txt

After you have your packages you can run the following command: "python3 -m uvicorn fast_api:app --reload"

NOTE: Your python command may be different from python3, thats just how I have mine setup
