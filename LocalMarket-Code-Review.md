# LocalMarket Code Review
* Code Analysis 代码分析
* Data Design 数据设计
* Work Flow 运转流程
* Template Appliance 模版应用

## Code Analysis 代码分析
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

### Homepage Files
* client/templates/app-body.html
* client/templates/home.html
* client/templates/home.js 
* lib/router.js

### Homepage Items
#### 1 News
**{{latestNews.text}}**
* client/templates/home.js
  - News.latest();
```
News.latest = function() {
  return News.findOne({}, {sort: {date: -1}, limit: 1});
}
```
* lib/news.js
  - News = new Mongo.Collection('news');

#### 2 What's Cooking
**{{#each activities}}**
* client/templates/home.js
  - Activities.latest();
```
Activities.latest = function() {
  return Activities.find({}, {sort: {date: -1}, limit: 1});
}
```
* server/publications.js
  - Meteor.publish('latestActivity')
* lib/router.js
  - HomeController 
  - Meteor.subscribe('latestActivity')

#### 3 Our Recipes
**{{#each featuredRecipes}}**
```
  featuredRecipes: function() {
    var recipes = _.values(RecipesData);
    var selection = [];
    
    for (var i = 0;i < FEATURED_COUNT;i++)
      selection.push(recipes.splice(_.random(recipes.length - 1), 1)[0]);

    return selection;
  },
```
* lib/recipes-data.js 
  - RecipesData 大数组

### What's Cooking
#### HTML View
* client/templates/whats-cooking.html 
  - activities
#### Data Model
* lib/activities.js 

### Our Recipes
#### HTML View
* client/templates/recipes.html
* client/templates/recipe-item.html 

#### Data Model
* lib/recipes-data.js 

### resources
#### splash app启动加载图片
* resources/splash/

#### icons app使用icon
* resources/icons/

### public
* img
* icon

### lib
* routes.js
* reciptes-data.js
* activities.js
* bookmarks.js



