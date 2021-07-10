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
