You will need the following to get started:

* A web server with URL rewriting
 - PHP 5.5 or newer
 - A SSL certificate will be required in production environments! Check out [HTTPS Is Easy](https://httpsiseasy.com/) for help setting this up!  
* [Composer](https://getcomposer.org/)
* [Yarn](https://yarnpkg.com/) or [npm](https://www.npmjs.com/)

### Installing
#### Clone the project:
```
git clone https://github.com/devsavage/slim-3-authentication.git your-project-name
```

#### Install the composer dependencies:
```bash
$ cd your-project-name && composer install
```

#### Inside your project folder, install the node dependencies using yarn or npm:
```bash
$ yarn install
```

#### Rename *_.env-example_* to *_.env_*

#### Update *_.env_* to your project's configuration
```bash
APP_ENV=development
```
You will need to update the APP_ENV variable to "production" when serving your application outside of a local environment!

#### Build assets (prodution or development)
```bash
$ yarn prod
```

```bash
$ yarn dev
```

#### You will also need Google reCAPTCHA API keys. Get them [here](https://www.google.com/recaptcha).

*If you would like to completely disable reCAPTCHA, see this [page](https://github.com/devsavage/slim-3-authentication/wiki/Completely-remove-reCAPTCHA)*