## How to start
Clone the repo ```https://github.com/tysonkaufmann/su-go.git```
#### To install the application packages:
- Navigate to the `su-go/frontend` directory and run the command `npm install`
  - This will install all required packages for the frontend
- After, navigate to the `su-go/backend` directory and run the command `npm install`
  - This will install all required packages for the backend
- While in the `su-go/backend` directory - create a .env file if one does not exist already, and populate it with a mongodb atlas URI, a JWT token string, an email, and email password (email is used for sending authentication emails). The `.env` file should like like the following:
> `su-go/backend/.env`
> ```
> ATLAS_URI=mongodb+srv://<string here>
> JWT_SECRET=<string here>
> EMAIL=<email here>
> EMAIL_PASSWORD=<email password here>
> ```

#### To initialize the application:
- Navigate to the `su-go/backend` directory and run the command `npm start`
  - This will initialize the backend server on the default port `5000`
  - On local the backend application runs on `http://localhost:5000/`
- Navigate to the `su-go/frontend` directory and run the command `npm start`
  - This will initialize the frontend server on the default port `3000`
  - On local the frontend application runs on `http://localhost:3000/`


