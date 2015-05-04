问题：用ionic 键盘显示后页面上顶，键盘隐藏后页面不下来，页面下半部分变成空白

there are a few bugs reports related to this on https://github.com/meteoric/meteor-ionic/issues/130#issuecomment-87706446

1. Clone the repo into your app's packages directory:

  `$ cd yourApp/packages`

  `$ git clone https://github.com/meteoric/meteor-ionic.git meteoric:meteor-ionic`

2. Removing the com.ionic.keyboard dependency (https://github.com/meteoric/meteor-ionic/blob/master/package.js#L8-L10). 