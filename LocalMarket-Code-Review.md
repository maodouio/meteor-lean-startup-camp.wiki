## Code
### Code Download
* git clone https://github.com/kevingzhang/localmarket
* meteor create --example localmarket
* Demo at http://localmarket.meteor.com

### Code Tree
```
li@MacbookAir ~/Github/localmarket$ tree -L 2
.
├── README.md
├── client
│   ├── head.html
│   ├── helpers.js
│   ├── init.js
│   ├── lib
│   ├── stylesheets
│   └── templates
├── cordova-build-override
│   └── platforms
├── lib
│   ├── activities.js
│   ├── bookmarks.js
│   ├── news.js
│   ├── recipes-data.js
│   └── router.js
├── mobile-config.js
├── packages
│   └── request
├── public
│   ├── apple-touch-icon-precomposed.png
│   ├── favicon.png
│   ├── font
│   ├── icon
│   └── img
├── resources
│   ├── icons
│   └── splash
└── server
    ├── _settings.js
    ├── publications.js
    └── users.js

17 directories, 15 files
```

## Homepage
### Homepage Html
* client/templates/app-body.html
* client/templates/home.html
* lib/router.js

### Homepage 
* client/templates/home.html
* client/templates/home.js 

### Homepage Data
#### 1 News
* lib/news.js
  - News = new Mongo.Collection('news');

#### 2 Activities
* What's Cooking
  - activities
* client/templates/home.js
  - Activities.latest();
* server/publications.js
  - Meteor.publish('latestActivity')
* lib/router.js
  - HomeController 
  - Meteor.subscribe('latestActivity')

#### 3 Recipes
* Our Recipes
  - featuredRecipes

## What's Cooking
### HTML View
* client/templates/whats-cooking.html 
  - activities
### Data Model
* lib/activities.js 

## Our Recipes
### HTML View
* client/templates/recipes.html
* client/templates/recipe-item.html 

### Data Model
* lib/recipes-data.js 

## resources
### splash app启动加载图片
* resources/splash/

### icons app使用icon
* resources/icons/

## public
### img
### icon

## lib
### routes.js
### reciptes-data.js
### activities.js
### bookmarks.js



