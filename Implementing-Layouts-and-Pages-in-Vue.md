This post covers routing to defined templates and pages in Vue. We'll start with [a basic app created through the Vue CLI](https://github.com/TachyonCMS/tachyon-framework/wiki/Steps-to-initialize-an-Amplify-Vue,-Vuetify,-Vuex,-Vue-Router,-i18n-project) and implement routes that define the page and template. 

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

We'll get rid of `/views` and add new `/layouts` and `/pages` directories.

## Implementation Points

### App.vue

### /router/



