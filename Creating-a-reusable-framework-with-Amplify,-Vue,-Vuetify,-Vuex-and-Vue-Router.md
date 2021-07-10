This is the first in a short series of articles about using ActiveRules concepts to create a CMS app. The CMS is in response to my need for a way to [manage content and services across hundreds or thousands of parked domains](https://bwinkers.medium.com/parking-for-pennies-33975bb4c081) and [what I found lacking in the current CMS options](https://medium.com/swlh/not-content-with-contentful-5b4d3bdb21b3). In this article, I define the goals and initialize all the pieces of a default Vue and Amplify project. 

## Overview

I want to use this framework to support a number of skinned applications in a flexible manner. The CMS app is just the first concrete example. A major goal is keeping it simple. Given finite resources, time spent on infrastructure is time that can't be spent on features.

Flexibility and simplicity are often at odds with each other, the key is determining which is most important for each piece of the framework.

I rely on default Amplify and Vue behaviors where possible to minimize the tooling we need to create from scratch. The build and deployment process is seldom a differentiator in the marketplace, time is always better spent on features.

Unlike most tech articles, this series will be heavier on the "why" than the "how". The "how" changes rapidly in both the Vue and Amplify worlds, especially with Vue 3 in the mix. By understanding the "why" one can adapt to those changes better. The particular "how" for this iteration is available in a [separate post](.

## Functional Requirements

### Signup and Account Creation

#### Data Collection

1. We must collect as little [PII](https://www.gsa.gov/reference/gsa-privacy-program/rules-and-policies-protecting-pii-privacy-act) as possible
2. A valid email must be provided during account creation.

I self-impose the requirement to keep as little personal data as possible. There is also a trove of evidence that the more data you try to collect, the more friction is created. That leads to higher drop off rates.

The only data we **require** at sign up is an email address that becomes the login. We will optionally accept a mobile phone number that will then be used in the account verification process.

#### Signup Flow

1. A link to "Signup" must always be visible in the app bar.
2. The account creation pages must be localized.
3. The account creation pages must support site specific styling.

A "logged in" user may need to create a second account. We don't want to force them to logout to start that process, especially if they need to create more than one.

Localization and styling are always important for skinnable, reusable sites.

### Auth

**Auth** covers _authentication_ an _authorization_ in this context.

#### Login Username

1. A valid email must be used for the login.

We want accounts to use an email address as the login. It's a low friction solution that works well for sites a user may not visit very often. 

To cement that decision, Cognito doesn't support a `lost username` flow, only a `lost password` flow which requires knowledge of the username. Until there is a **need** I want to rely on off-the-shelf solutions provided within the AWS tools. It's unlikely someone would forget the email they used to sign up.  They may not have access to that email anymore, but that would break a password reset flow as well and is a problem we'll address later.

#### Auth Flow

1. The app must be able to initiate the auth flow in response to requests for resources.
2. A user must be able to `login` and `logout` at anytime of their own choosing.
3. The auth screens need to support localization, the auth URLs do not. In a perfect world the URL segments would match the verbiage used, but being pragmatic we'll allow the URL parts and APIs to be statically defined. 

### App Bar

We want a branded app bar with options. The branding will be on the left-hand side. A name and/or logo can be defined. A Vuetify appbar config object may be provided to set colors, fonts and styles.

The right-hand side will have authentication and user options. Unauthenticated users will have two options, login and sign-up. The wording for the links will be localized, but the URL or link structure will be static.

Once authenticated, the sign-up and login links are replaced by links for the user to self-manage their account. This includes both the native Amplify credential features and the application 

### Auth Flow

We want to offer a localized auth experience. The wording, color and styles can all be localized. The flow will be the same for all.

### Side Menu

We'll use a side menu with common behavior. The menu options will be app specific and localized.


### Footer

We'll use a set of common footer links combined with app specific options. The wording and styles with localized.

## Create a Vue project

```bash
vue create tachyon-framework
```

Choices:

```bash
? Please pick a preset: 
❯ Default ([Vue 2] babel, eslint) 
  Default (Vue 3) ([Vue 3] babel, eslint) 
  Manually select features 
```

Change to the project directory.

```bash
cd activerules-framework
```

## Amplify Support

```bash
amplify init
```

Options:

```bash
? Enter a name for the project tachyonframework
The following configuration will be applied:

Project information
| Name: tachyonframework
| Environment: dev
| Default editor: Visual Studio Code
| App type: javascript
| Javascript framework: vue
| Source Directory Path: src
| Distribution Directory Path: dist
| Build Command: npm run-script build
| Start Command: npm run-script serve

? Initialize the project with the above configuration? (Y/n) y
```

Use the authentication method you prefer, it makes no difference to the end product.

```bash
? Select the authentication method you want to us
e: (Use arrow keys)
❯ AWS profile 
  AWS access keys 
```

### Amplify Auth

```bash
amplify add auth
```

```bash
 Do you want to use the default authentication and security configu
ration? Manual configuration
 Select the authentication/authorization services that you want to 
use: User Sign-Up, Sign-In, connected with AWS IAM controls (Enable
s per-user Storage features for images or other content, Analytics,
 and more)
 Please provide a friendly name for your resource that will be used
 to label this category in the project: tachyonframework4274e191427
4e191
 Please enter a name for your identity pool. tachyonframework4274e1
91_identitypool_4274e191
 Allow unauthenticated logins? (Provides scoped down permissions th
at you can control via AWS IAM) No
 Do you want to enable 3rd party authentication providers in your i
dentity pool? No
 Please provide a name for your user pool: tachyonframework4274e191
_userpool_4274e191
 Warning: you will not be able to edit these selections. 
 How do you want users to be able to sign in? Email or Phone Number


 Do you want to add User Pool Groups? Yes
? Provide a name for your user pool group: admin
? Do you want to add another User Pool Group Yes
? Provide a name for your user pool group: support
? Do you want to add another User Pool Group No
✔ Sort the user pool groups in order of preference · admin, support Do you want to add an admin queries API? Yes
? Do you want to restrict access to the admin queries API to a spec
ific Group Yes
? Select the group to restrict access with: admin
 Multifactor authentication (MFA) user login options: OPTIONAL (Ind
ividual users can use MFA)
 For user login, select the MFA types: Time-Based One-Time Password
 (TOTP)
 Please specify an SMS authentication message: Your authentication 
code is {####}
 Email based user registration/forgot password: Enabled (Requires p
er-user email entry at registration)
 Please specify an email verification subject: Your verification co
de
 Please specify an email verification message: Your verification co
de is {####}
 Do you want to override the default password policy for this User 
Pool? Yes
 Enter the minimum password length for this User Pool: 8
 Select the password character requirements for your userpool: Requ
ires Lowercase, Requires Uppercase, Requires Numbers
 Warning: you will not be able to edit these selections. 
 What attributes are required for signing up? Email
 Specify the apps refresh token expiration period (in days): 30
 Do you want to specify the user attributes this app can read and w
rite? No
 Do you want to enable any of the following capabilities? 
 Do you want to use an OAuth flow? No
? Do you want to configure Lambda Triggers for Cognito? Yes
? Which triggers do you want to enable for Cognito 
```

## Add Amplify modules

```bash
yarn add aws-amplify @aws-amplify/ui-vue
```

## Update main.js

Add the following:

```javascript
import '@aws-amplify/ui-vue';
import Amplify from 'aws-amplify';
import awsconfig from './aws-exports';

Amplify.configure(awsconfig);
```

## Update App.vue

Add the following:

```bash
<amplify-authenticator>
    <div>
      My App
      <amplify-sign-out></amplify-sign-out>
    </div>
  </amplify-authenticator>
```

## Install Vuetify

```bash
vue add vuetify
```

Options:

```bash
? Choose a preset: Default (recommended)
```

## Install i18n Localization

```bash
vue add i18n
```

Options:

```bash
? The locale of project localization. en-US
? The fallback locale of project localization. en-US
? The directory where store localization messages of project. It s 
stored under `src` directory. locales
? Enable locale messages in Single file components ? No
```

## Install Vue Router

```bash
vue add router
```

Options:

```bash
? Use history mode for router? (Requires proper server setup for in
dex fallback in production) No
```

## Install Vuex

```bash
vue add vuex
```


