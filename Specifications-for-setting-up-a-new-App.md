<h1 id="Overview" data-renderer-start-pos="1" style="margin: 0px; padding: 0px; font-size: 1.714em; font-style: normal; line-height: 1.166; color: rgb(23, 43, 77); font-weight: 500; letter-spacing: -0.01em; text-transform: none; scroll-margin-top: 56px; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Overview<span role="presentation" class="heading-anchor-wrapper" style="position: absolute; height: 1.16667em; margin-left: 6px;"><button aria-label="Copy link to heading" class="css-779anb" aria-describedby="761val-tooltip" style="font-family: inherit; display: inline; outline: none; background-color: transparent; border: none; color: var(--ds-icon, #42526E); cursor: pointer; right: 0px; padding-left: 0px; padding-right: 0px; opacity: 0; transform: translate(-8px, 0px); transition: opacity 0.2s ease 0s, transform 0.2s ease 0s;"><span role="img" aria-label="Copy" class="css-1afrefi" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 24px; height: 24px; --icon-primary-color:var(--ds-icon-subtle, #6B778C); --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><g fill="currentColor" fill-rule="evenodd"><path d="M12.856 5.457l-.937.92a1.002 1.002 0 000 1.437 1.047 1.047 0 001.463 0l.984-.966c.967-.95 2.542-1.135 3.602-.288a2.54 2.54 0 01.203 3.81l-2.903 2.852a2.646 2.646 0 01-3.696 0l-1.11-1.09L9 13.57l1.108 1.089c1.822 1.788 4.802 1.788 6.622 0l2.905-2.852a4.558 4.558 0 00-.357-6.82c-1.893-1.517-4.695-1.226-6.422.47"></path><path d="M11.144 19.543l.937-.92a1.002 1.002 0 000-1.437 1.047 1.047 0 00-1.462 0l-.985.966c-.967.95-2.542 1.135-3.602.288a2.54 2.54 0 01-.203-3.81l2.903-2.852a2.646 2.646 0 013.696 0l1.11 1.09L15 11.43l-1.108-1.089c-1.822-1.788-4.802-1.788-6.622 0l-2.905 2.852a4.558 4.558 0 00.357 6.82c1.893 1.517 4.695 1.226 6.422-.47"></path></g></svg></span></button></span></h1><p data-renderer-start-pos="11" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 16px; line-height: 1.714; font-weight: 400; letter-spacing: -0.005em; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This serves as a general guide to collect assets from the client in order to prepare a new mobile app build that is ready for the app stores. Specific variations (e.g. different app icon for iOS vs Android) can be accommodated if they are supported by the app stores.</p><div class="ak-editor-panel css-2yylw6" data-panel-type="info" style="margin: 0.75rem 0px 0px; padding: 8px; border-radius: 3px; min-width: 48px; display: flex; position: relative; -webkit-box-align: baseline; align-items: baseline; word-break: break-word; background-color: var(--ds-background-accent-blue-subtlest, #DEEBFF); color: rgb(23, 43, 77); clear: both; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ak-editor-panel__icon" style="margin: 0px; padding: 0px 8px 0px 0px; flex-shrink: 0; height: 24px; width: 24px; box-sizing: content-box; text-align: center; user-select: none; color: var(--ds-icon-information, #0052CC);"><span role="img" aria-label="Panel info" class="css-snhnyn" style="display: inline-flex; flex-shrink: 0; line-height: 1; vertical-align: middle; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" role="presentation"><path fill-rule="evenodd" clip-rule="evenodd" d="M12 22C9.34784 22 6.8043 20.9464 4.92893 19.0711C3.05357 17.1957 2 14.6522 2 12C2 9.34784 3.05357 6.8043 4.92893 4.92893C6.8043 3.05357 9.34784 2 12 2C14.6522 2 17.1957 3.05357 19.0711 4.92893C20.9464 6.8043 22 9.34784 22 12C22 14.6522 20.9464 17.1957 19.0711 19.0711C17.1957 20.9464 14.6522 22 12 22V22ZM12 11.375C11.6685 11.375 11.3505 11.5067 11.1161 11.7411C10.8817 11.9755 10.75 12.2935 10.75 12.625V15.75C10.75 16.0815 10.8817 16.3995 11.1161 16.6339C11.3505 16.8683 11.6685 17 12 17C12.3315 17 12.6495 16.8683 12.8839 16.6339C13.1183 16.3995 13.25 16.0815 13.25 15.75V12.625C13.25 12.2935 13.1183 11.9755 12.8839 11.7411C12.6495 11.5067 12.3315 11.375 12 11.375ZM12 9.96875C12.4558 9.96875 12.893 9.78767 13.2153 9.46534C13.5377 9.14301 13.7188 8.70584 13.7188 8.25C13.7188 7.79416 13.5377 7.35699 13.2153 7.03466C12.893 6.71233 12.4558 6.53125 12 6.53125C11.5442 6.53125 11.107 6.71233 10.7847 7.03466C10.4623 7.35699 10.2812 7.79416 10.2812 8.25C10.2812 8.70584 10.4623 9.14301 10.7847 9.46534C11.107 9.78767 11.5442 9.96875 12 9.96875Z" fill="currentColor"></path></svg></span></div><div class="ak-editor-panel__content" style="margin: 1px 0px; padding: 0px; flex: 1 0 0px; min-width: 0px;"><p data-renderer-start-pos="281" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">This is not an exhaustive list of configurable assets on the mobile app. Additional customisations can be considered during the development phase, but is out-of-scope for this document.</p></div></div><h1 id="App-store-assets" data-renderer-start-pos="469" style="margin: 1.667em 0px 0px; padding: 0px; font-size: 1.714em; font-style: normal; line-height: 1.166; color: rgb(23, 43, 77); font-weight: 500; letter-spacing: -0.01em; text-transform: none; scroll-margin-top: 56px; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">App store assets<span role="presentation" class="heading-anchor-wrapper" style="position: absolute; height: 1.16667em; margin-left: 6px;"><button aria-label="Copy link to heading" class="css-779anb" style="font-family: inherit; display: inline; outline: none; background-color: transparent; border: none; color: var(--ds-icon, #42526E); cursor: pointer; right: 0px; padding-left: 0px; padding-right: 0px; opacity: 0; transform: translate(-8px, 0px); transition: opacity 0.2s ease 0s, transform 0.2s ease 0s;"><span role="img" aria-label="Copy" class="css-1afrefi" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 24px; height: 24px; --icon-primary-color:var(--ds-icon-subtle, #6B778C); --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><g fill="currentColor" fill-rule="evenodd"><path d="M12.856 5.457l-.937.92a1.002 1.002 0 000 1.437 1.047 1.047 0 001.463 0l.984-.966c.967-.95 2.542-1.135 3.602-.288a2.54 2.54 0 01.203 3.81l-2.903 2.852a2.646 2.646 0 01-3.696 0l-1.11-1.09L9 13.57l1.108 1.089c1.822 1.788 4.802 1.788 6.622 0l2.905-2.852a4.558 4.558 0 00-.357-6.82c-1.893-1.517-4.695-1.226-6.422.47"></path><path d="M11.144 19.543l.937-.92a1.002 1.002 0 000-1.437 1.047 1.047 0 00-1.462 0l-.985.966c-.967.95-2.542 1.135-3.602.288a2.54 2.54 0 01-.203-3.81l2.903-2.852a2.646 2.646 0 013.696 0l1.11 1.09L15 11.43l-1.108-1.089c-1.822-1.788-4.802-1.788-6.622 0l-2.905 2.852a4.558 4.558 0 00.357 6.82c1.893 1.517 4.695 1.226 6.422-.47"></path></g></svg></span></button></span></h1><div class="pm-table-container with-shadow-observer" data-layout="full-width" style="margin: 0px auto 16px; padding: 0px; position: relative; box-sizing: border-box; clear: both; z-index: 0; transition: all 0.1s linear 0s; display: flex; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; width: 1270px; left: -255px;"><div class="pm-table-wrapper" style="margin: 0px; padding: 0px; overflow-x: auto; display: flex;"><div class="sentinel-left" style="margin: 0px; padding: 0px; height: calc(100% - 24px); width: 0px; min-width: 0px;"></div>

Item | Requirements iOS | Requirements Android | Notes
-- | -- | -- | --
App Name | Max 30 characters. | Max 30 characters.  
App description (short) | N/A | Max 80 characters. |  
App description (long) | Max 4000 characters. | Max 4000 characters. |  
Square, 512px x 512px | Preferably in PNG.
App icons \| Apple Developer Documentation | Google Play icon design specifications  \|  Android Developers
N/A | 1024px x 500px | PNG or JPEG.
https://help.apple.com/app-store-connect/#/dev910472ff2 | Add preview assets to showcase your app - Play Console Help | It is best if we produce the screenshots on behalf of the client, unless they have a dedicated mobile app team that is familiar with the app submission process.The client should be able to dictate which screens to be used.
Required | URL for the privacy policy that will be linked in the app store listing.
Launching \| Apple Developer Documentation | Splash screens  \|  Android Developers | Preferably in PNG. The app icon will be used as default if no custom splash screen is provided.
Required | Select which countries the app will be available in.
Required | Will be shown in the app.
Required | Will be shown in the app.
Required | Will be shown in the app.

</div></div>Overview
This serves as a general guide to collect assets from the client in order to prepare a new mobile app build that is ready for the app stores. Specific variations (e.g. different app icon for iOS vs Android) can be accommodated if they are supported by the app stores.

This is not an exhaustive list of configurable assets on the mobile app. Additional customisations can be considered during the development phase, but is out-of-scope for this document.

App store assets
Item

Requirements

Notes

iOS

Android

App name

Max 30 characters.

 

App description (short)

N/A

Max 80 characters.

 

App description (long)

Max 4000 characters.

 

App icon

Square, 512px x 512px

Preferably in PNG.

[App icons | Apple Developer Documentation](https://developer.apple.com/design/human-interface-guidelines/foundations/app-icons/) 

Google Play icon design specifications  |  Android Developers 

Feature graphic

N/A

1024px x 500px

PNG or JPEG.

App screenshots preview

https://help.apple.com/app-store-connect/#/dev910472ff2

[Add preview assets to showcase your app - Play Console Help](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en#:~:text=For%20apps%2C%20you%20must%20provide,portrait%20screenshots%20(minimum%201080x1920px).) 

It is best if we produce the screenshots on behalf of the client, unless they have a dedicated mobile app team that is familiar with the app submission process.

The client should be able to dictate which screens to be used.

Privacy policy URL

Required

URL for the privacy policy that will be linked in the app store listing.

Splash screen image (the image you see when you start the app)

[Launching | Apple Developer Documentation](https://developer.apple.com/design/human-interface-guidelines/patterns/launching/) 

Splash screens  |  Android Developers 

Preferably in PNG. The app icon will be used as default if no custom splash screen is provided.

Country availability

Required

Select which countries the app will be available in.

Privacy policy text

Required

Will be shown in the app.

Terms & conditions text

Required

Will be shown in the app.

User consent statement

Required

Will be shown in the app.

UI assets
Item

Requirements

Item

Requirements

App colours

Minimum of 3 theme colours: primary, secondary, utility (used in interactable elements like buttons).

Additional colours for texts, background, and other UI elements can also be provided.

Typography

Client should provide all font files if custom typography is required. Otherwise, a default typography (Averta) will be used.

Client may choose to use different fonts for header texts (e.g. headings, title) vs normal texts. This distinction is supported.

Landing screen (shown in first app start, can be used as mini tutorial or intro to the app/product)

Client may choose to provide images and texts to be used in the landing screens.

If nothing is provided, we can disable the landing screen.

Landing (splash) screens should be at the following resolution:

320x480px
480x800px
720px1280px
960x1600px
1280x1920px