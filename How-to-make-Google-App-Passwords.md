This was previously documented in backendtemplate README, but it's since been automated. Thought it'd be good to track how we did it in case we ever need to manually create one. We might want to make an app-specific app password for big time production apps where we don't want to use the default. But in reality using the same gmail app pw for all our apps should be fine

------------------------------------------------

These steps allow Django to send emails to users.

We need to obtain an App Password for bruthurs.inc@gmail.com to allow the app to send emails on behalf of that account.

1. Log in to bruthurs.inc@gmail.com on Google
1. Go to **Manage your Google Account** via the dropdown in the top right corner
1. Go to the **Security** page (left side)
1. Select **2-Step Verification**
1. Scroll down to **App passwords** and click it
1. Create a new app matching `MY_HEROKU_APP_NAME` and copy the provided password

Now we can set the `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` environment variables.

1. `heroku config:set EMAIL_HOST_PASSWORD="PASTE_PASSWORD_HERE" --app MY_HEROKU_APP_NAME`
1. `heroku config:set EMAIL_HOST_USER=bruthurs.inc@gmail.com --app MY_HEROKU_APP_NAME`