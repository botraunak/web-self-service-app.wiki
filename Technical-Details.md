## File Naming Conventions

The Javascript files are named according to the function they perform. Every task has a seperate file.

- .config.js ( Used for creating angular configuration files )
- .directive.js ( Used for defining a directive in the project )
- .service.js ( Creating Services for the project )
- .component.js ( Creating Controllers for the project )
- .filter.js ( Creating Angular Filters for the project )
- .factory.js ( Creating a factory )
- .module.js ( Create a new module in the project )

## Project Structure

The project follows a modular structure where features are group by directories for example everything related to accounts happens in the `src/accounts` directory. This creates a separation and people can work on without changing multiple files across the project and focus on the module at hand.

```
├── app.config.js
├── app.constants.js
├── app.jsdoc.js
├── app.modules.js
├── app.routes.js
├── assets
│   ├── images
│   └── stylesheets
├── favicon.ico
├── global-translations
│   ├── locale-en.json
│   └── locale-hi.json
├── index.html
├── index.scss
└── src
    ├── common
    │   ├── 404.html
    │   ├── coming-soon.html
    │   ├── directives
    │   │   ├── api-validate
    │   │   └── translate-helper
    │   ├── factories
    │   ├── filters
    │   ├── main
    │   └── services
    ├── accounts
    │   ├── account-list
    │   ├── loan-account-detail
    │   └── savings-account-detail
    ├── authentication
    │   ├── forgot
    │   ├── login
    │   └── register
    ├── beneficiaries
    │   ├── beneficiaries-add
    │   ├── beneficiaries-edit
    │   ├── beneficiaries-list
    ├── charges
    ├── dashboard
    ├── loan-application
    ├── recent-transactions
    ├── tpt
    └── transfers
```

## Assets

All project assets `images` and `stylesheets` can be added to `app/assets` folder. 
- Use Sass Stylesheets in the folder and gulp will automatically catch up any stylesheets and add it to the build.

## Localization 

The web self service app has the ability to be localized for different regions. All text labels can be created as JSON files in the `src/global-translations` folder. By default the app comes in english. and this file can be used as a reference to add other languages. 

How can you add localization? 

* locale-en.json : Contains all the labels in english 

Add more files to the project for example if you want to add hindi as a language to the project you can add `locale-hi.json` to the folder. Copy all keys from locale-en and add Hindi data. 

To set the default language of the project you can update the `app.config.js` file 
Update the line `$translateProvider.preferredLanguage('en')` to update the value from `en` (English) to your preferred language.

The app also has a directive in the `common` folder by the name of `translate-helper` Which can be added anywhere in the UI to give a dropdown to change language of the project. at any given time
* Note: When you add a new language make sure to add it as an option to the select of this directive if using `translate-helper`.

## Common Directives

### ApiValidate
The `api-validate` Directive can be used as UI elements where forms are present to show error messages from API. The api-validate directive works by adding the errors into the directive through a HTTP interceptor.

### TranslateHelper
The Translate helper directive can be used as means to change the web app language. The specifications of localization are discussed above.
