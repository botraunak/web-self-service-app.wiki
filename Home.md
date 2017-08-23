# Mifos Web Self Service App

## Getting Started

Install Dependencies for the project

    $ npm install
    $ bower install

To Run the development Server
    
    $ gulp serve


## Technologies Used

* AngularJS
* Angular UI Router
* Angular Material
* Sass
* Gulp
* Stylish, clean, responsive layout with original design
* BrowserSync for the ease of development

## Features

- Users are able to Authenicate 
- Users are able to View all their Accounts
- Able to see details of their individual Accounts
- View Recent Transactions
- View Charges
- Make transfers inter account to either loan or savings.
- Make third party transfers on the mifos platform
- Manage their beneficiaries
- Apply for Loans

## Configuration

You can change the api endpoint to point it to your fineract instance by changing the constant `BASE_URL`.
The constants file can be found at `app/app.constants.js`

## Creating a Production Build

The project comes with a gulp task to create a production build. 

    $ gulp build

This task will create a `dist` folder which can be used as an production build, to test the production build locally you have another task to serve it locally, to check if everything works fine before deploying.

    $ gulp serve:dist

## Deploy to Github Pages

You can directly host the web self service app on github pages for demo purposes

    $ gulp build
    $ gulp deploy

