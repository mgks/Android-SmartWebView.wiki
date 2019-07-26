# Google AdMob

Find more about AdMob implemented in the project and instructions to set-up admob for your app.

## Setting up admob
* Signup for AdMob account
* Add app and fill required information
* Open `Settings > Publisher ID` copy it
* Edit `SmartWebView.java` and set `ASWV_ADMOB` to your Publisher ID

# Chrome Tab for External URLs

Configure Chrome tab to render external links with chrome engine within your app, instead of using native webview or web browser.

## Setting up firebase
* First enable `ASWP_EXTURL` to open URL externally instead of native webview
* Now set `ASWP_TAB` to `true` to let links to be handled by default chrome browser engine

# Firebase Cloud Messaging

Find more about FCM implemented in the project and instructions to set-up firebase for your server.

## Files in use

**FBInstanceIDService**
```
Updates User Token/ID and logs fresh tokens
```

**FBMessagingService**
```
Receives data and builds notifications
```

## Setting up firebase
* Signup for Firebase account
* Add project and fill required information
* Open `Settings > Project settings > Add firebase to your Android app`
* Enter package name you're using currently
* Download config file `google-services.json` and save it to `\app` directory

## Sending notifications from your server
*Create a POST request with headers*
URL `https://fcm.googleapis.com/fcm/send`
content-type: `application/json`
authorization: `key=____your_server_key_here___` (Firebase > Settings > Cloud Messaging > Server key)

*Required JSON Data*
```
{ "notification": {
    "title": "___title_string___",
    "text": "___text_string___",
     "click_action": "Open_URI"
  },
    "data": {
    "uri": "___the_URL_where_you_want_users_to_send__"
    },
  "to" : "___user_token___"
}
```

## How to acquire fresh User Token
SWV creates a cookie `FCM_TOKEN` with latest token eveytime app opened that can be saved to your server.

Token is also saved as Log.d `FCM_TOKEN` for testing.

# GPS Live Location Tracking

Here's how you can use SWV to get current or live location of your users, useful for geo mapping and location based services.

## Files in use

**GPSTrack**
```
Updates User location on every 1 metre distance and 5 seconds
```

## Getting GPS location
* Enable `ASWP_LOCATION` for updates
* Look for `lat` and `long` cookies set for `ASWV_URL`

## For Offline Files
Make a url (hyperlink) request starting with `offloc:refresh`, that reloads the page with additional query `?loc=lattitude,longitude` that can be broken with javascript to get lattitude and longitude separately in an array.

# Switching Between App Layouts

You can change default layout of SWV with accordance to your need.

## Files in use

**res/activity_main**
```
Default activity layout with clean fullscreen view without any banner or button
```

**res/drawer_main**
```
Drawer activity layout with drawer menu and header and search view
```

## Setting up a default layout
* Change `ASWV_LAYOUT` to change default layout
* Set `0` for default full screen
* Set `1` for drawer layout

## Note
More layout will be added as newer update rollouts.

# Sharing external data with the app

Learn how to share external links and data with your app/server.

## Files in use

**ShareActivity**
```
Handles content received from other apps as intent
```

## Setting up share intent
* Change `ASWV_SHAREURL` as needed
* By deafault `ASWV_SHAREURL` is set to `ASWV_URL/share`
* Complete redirection URL is `ASWV_SHAREURL+"?text="+share+"&link="+urlStr` where `share` is complete intent data received and `urlStr` is a strip from intent data to look for any URLs available.
* If you don't want to use redirection, these variables can also be set as cookies