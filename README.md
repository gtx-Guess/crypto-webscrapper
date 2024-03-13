This is a vue/fastapi webapp that scrapes data from a crypto website.
The backend gets the data in raw html off the crypto site and then parses it into a useable format for my frontend.
The front end make a request to the fastapi server to get the data and display it in a table on the screen

# TO RUN LOCALLY
You have to run the backend and frontend seperately currently.

## FRONT END
CD into crypto-vue and do an npm install
After which you should be able to just run "npm run dev" that will run vite in dev mode
