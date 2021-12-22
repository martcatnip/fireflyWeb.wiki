# Use Ionic framework to create make this a cross-platform application

It was proposed in December 2021 that React flavor of Ionic framework would be a well balanced choice.  Here are some of the considerations.

## Hosting

If we only target a web application, hosting in China or access an overseas host from China would always be a concern.

With Ionic, we can build both web application and (hybrid) mobile application. The latter would not require hosting.

We'll still have some concern over API connections, but it's one less concern.

## Convenience

Granted, for users to use a mobile app is less convenient than just visiting a website. But "Side-loading" on Android makes it very convenient (for us) to deploy. And Android is widely available. Our app won't be very demanding, so virtually any smart phone would work.

## Roughly same level of efforts

Writing cross-platform applications with Ionic is almost the same as coding a pure web application. We can evaluate how to migrate the React parts previously created. If it turns out re-creating the UI is a better choice, the level of efforts should be manageable.



