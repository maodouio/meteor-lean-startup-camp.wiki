## Code Download
* git clone https://github.com/kevingzhang/localmarket
* meteor create --example localmarket

## Code Tree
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

### Homepage 
* client/templates/app-body.html
* client/templates/home.html
* lib/router.js

### Data
* latestActivity
* server/publications.js
  - Meteor.publish('latestActivity')
* lib/router.js
  - HomeController 
  - Meteor.subscribe('latestActivity')
