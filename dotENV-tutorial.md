## Introduction
This tutorial is created since the application is moving on to the usage of [.env](https://github.com/motdotla/dotenv) to replace constConfig.js in previous versions.

## Reasons
The main reason is security issues since posting the sensitive data is not an option. Moreover, now there could be better customization of data between development and production machines.

## Usage
1. Rename the `.env.template.js` file to `.env`
2. Follow instructions within the file
3. Fill in the various values.

## Working copy
You could attempt to create your own accounts to obtain these secrets for testing. You will need:
1. Captcha (Google)
2. Gmail (Google)
3. Ethereal Mail (Nodemailer for testing and development)