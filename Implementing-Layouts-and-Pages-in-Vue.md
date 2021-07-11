This post covers routing to defined [templates](https://vuetifyjs.com/en/features/layouts/) and pages in Vue. We'll start with [a basic app created through the Vue CLI](https://github.com/TachyonCMS/tachyon-framework/wiki/Steps-to-initialize-an-Amplify-Vue,-Vuetify,-Vuex,-Vue-Router,-i18n-project) and implement routes that define the page and template. 

## The Starting Point

If you created the app through the Vue CLI and `vue add router` you will have a route file similar to this.

```javascript
import Vue from 'vue'
import VueRouter from 'vue-router'
import Home from '../views/Home.vue'

Vue.use(VueRouter)

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  },
  {
    path: '/about',
    name: 'About',
    // route level code-splitting
    // this generates a separate chunk (about.[hash].js) for this route
    // which is lazy-loaded when the route is visited.
    component: () => import(/* webpackChunkName: "about" */ '../views/About.vue')
  }
]

const router = new VueRouter({
  routes
})

export default router
```

### The Good

It enables code splitting out-of-the-box.

```javascript
// route level code-splitting
// this generates a separate chunk (about.[hash].js) for this route
// which is lazy-loaded when the route is visited.
    component: () => import(/* webpackChunkName: "about" */ '../views/About.vue')
```

### And the Bad

1. The component is responsible for all the output. We can still implement reuse within each component, but it could be hard to maintain consistency between similar pages.

2. The routes are all in one file. That makes creating reusable features with routing harder.

## The Solution

We will implement the concept of _layouts_ and _pages_. There will be a handful of layouts that define the app bar, side menu and footer. These layouts will be shared amongst pages. The pages will define the specific content or functionality that the visitor is interested in.

The routes will be broken up, so each feature can maintain its own routes. This also aids in ensuring there are no route collisions.

## Enabling Layouts and Pages

### File Structure

Originally, the code used a file in `/views` to provide unique content.

```javascript
'../views/About.vue'
```

We'll change the name of `/views` to  `/pages` and add a `/layouts` directories.

## Implementation Points

There only a couple of small changes need to support this behavior.

1. Update App.vue

2. Update /router/index.js

3. Add new route files

### App.vue

Initially, you will see a template like this defined in a default Vue CLI app.

```javascript
<template>
  <div id="app">
    <div id="nav">
      <router-link to="/">Home</router-link> |
      <router-link to="/about">About</router-link>
    </div>
    <router-view/>
  </div>
</template>
```

We'll change that to:

```javascript
<template>
  <v-app>
    <component :is="currentLayout" v-if="isRouterLoaded">
      <transition name="fade" mode="out-in">
        <router-view />
      </transition>
    </component>
  </v-app>
</template>
```

We're using the [Vuetify `v-app`](https://vuetifyjs.com/en/api/v-app/)

```javascript
<v-app>
</v-app>
```

We'll map the component to the `routedLayout` after the router is loaded.

```javascript
<component :is="routedLayout" v-if="isRouted">
```

We then need to import each **layout** and include it in the exported components.

```javascript
// Layouts
import appLayout from './layouts/AppLayout'
import landingLayout from './layouts/LandingLayout'
import errorLayout from './layouts/ErrorLayout'
```

### /router/index.js

We want to remove any existing routes and move to loading routes from collections defined in individual files.

### /router/auth.js

### /router/homepage.js

### /router/required.js







