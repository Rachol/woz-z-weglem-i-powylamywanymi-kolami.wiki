# Prerequisites
1. Install Git for Windows (Use default settings)
	* Download: https://git-scm.com/download/win
2. Install Node.js
	* Download: https://nodejs.org/en/download/
3. Install MongoDB Community Edition
	* Instructions: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/
	* Download: https://www.mongodb.com/download-center#community
4. Clone this Git repository (From now one, I recommend to use Git Bash for any command line usage)
5. Install needed modules for the server side
	* cd server-src
	* npm install
	* npm install typings --global
	* typings install
	* cd ..
6. Install needed modules for angular source
	* cd angular-src
	* npm install
	* cd ..
7. Install nodemon, if not already installed
	* npm install -g nodemon
8. Instal angular cli
	* npm install -g @angular/cli@latest

# Running server and client side
1. Run the server side
	* npm start
2. Run the client side
	* ng serve

# Build/Bundle application
1. Build the angular application
	* ng build
2. Run the server side (built angular application resides on the server side)
	* ng serve

# Useful tools
* brackets.io ( IDE )
* Postman extension for chrome ( REST API testing)
* RoboMongo (MongoDB GUI)
* http://jsonplaceholder.typicode.com/ (Fake Onlilne REST API for Testing and Prototyping)
* http://bootswatch.com/ (Free themes for bootstrap)