教程：http://meteortips.com/tutorial/custom-registration-form/

文档：http://docs.meteor.com/#/full/accounts_ui_config

Which fields to display in the user creation form. One of 'USERNAME_AND_EMAIL', 'USERNAME_AND_OPTIONAL_EMAIL', 'USERNAME_ONLY', or 'EMAIL_ONLY' (default).

代码：
```
Accounts.ui.config({
requestPermissions: {
facebook: ['user_likes'],
github: ['user', 'repo']
},
requestOfflineToken: {
google: true
},
passwordSignupFields: 'USERNAME_AND_OPTIONAL_EMAIL'
});
```
passwordSignupFields的四种选择：

1. 用户名和邮件：'USERNAME_AND_EMAIL',
2. 用户名，邮件可选： 'USERNAME_AND_OPTIONAL_EMAIL', 
3. 只用户名：'USERNAME_ONLY',
4. 只Email： 'EMAIL_ONLY'