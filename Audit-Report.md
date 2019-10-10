# Performance Audit Report

The purpose of this report is to compare the performance of a competitor site (http://todolistme.net/) with the to-do app hosted on https://todoapp-oc.000webhostapp.com in order to identify what works well and what doesn't if someday we decide to scale the app with the main focus to resources and functionalities.

To perform the audit, I am using https://web.dev/measure and Google Chrome developer tools (Audits, Network, and Performance).


## todolistme.net

### Performance score

![todolistme lighthouse performance](https://cdn1.imggmi.com/uploads/2019/9/28/9e6735576bafc31629593722e1d3f883-full.jpg)

These are the external resources used by this application:

* apis.google.com

* adservice.google.com

* code.jquery.com

* connect.facebook.net

* fonts.googleapis.com

* pagead2.googlesyndication.com

* platform.twitter.com

* google-analytics.com

* googletagservices.com

This application took 4.63 s to load. There were 91 requests to handle external and internal resources and 3.5 MB data retrieved through the network. The total size of the resources is 4.0 MB. The DOM content loading time was 2.29 s.

Summary from the total loading duration:

* code.jquery.com took 653 ms duration.

* There is a major slowness detected when calling apis.google.com for service called fast button. which is identified as 305 ms with 2.3 KB in size.

* apis.google.com took around 504 ms for sending fast button service.

* connect.facebook.net took 646 ms duration.

**Opportunities**

These suggestions can help the page load faster.

* Serve images in next-gen formats

* Minify JavaScript

* Remove unused CSS

* Reduce server response times (TTFB)

### Accessibility score: 38

These checks highlight opportunities to improve the accessibility of your web app. Only a subset of accessibility issues can be automatically detected so manual testing is also encouraged.

**Contrast**
 
This is the opportunity to improve the legibility of the content.

* Background and foreground colors do not have a sufficient contrast ratio.

**Best practices**

This item highlights common accessibility best practices.

* [id] attributes on the page are not unique

**Names and labels**

These are opportunities to improve the semantics of the controls in the application. This may enhance the experience for users of assistive technology, like a screen reader.

* `<frame>` or `<iframe>` elements do not have a title

* Image elements do not have `[alt]` attributes

* Form elements do not have associated labels

**Internationalization and localization**

This is the opportunity to improve the interpretation of the content by users in different locales.

* `<html>` element does not have a [lang] attribute

### Best Practices score: 71

**Issues:**

* Does not use HTTPS 

* Does not use HTTP/2 for all of its resources 

* Uses document.write()

* Includes front-end JavaScript libraries with known security vulnerabilities

### Progressive Web App 

These checks validate the aspects of a Progressive Web App

**Fast and reliable**

* Page load is not fast enough on mobile networks

* Current page does not respond with a 200 when offline

* start_url does not respond with a 200 when offline

**Installable**

* Does not use HTTPS

* Does not register a service worker that controls page and start_url

* Web app manifest does not meet the installability requirements

**PWA Optimized**

* Does not redirect HTTP traffic to HTTPS

* Is not configured for a custom splash screen

* Does not set an address-bar theme color

* Content is not sized correctly for the viewport

* Does not have a `<meta name="viewport">` tag with `width` or `initial-scale`

* Contains some content when JavaScript is not available

* Does not provide a valid `apple-touch-icon`


## to-do app

### Performance score

![to-do app lighthouse performance](https://cdn1.imggmi.com/uploads/2019/9/28/16ffebc3666ad2e59d1b5278adb7f98b-full.jpg)

The performance score is almost perfect because currently the to-do app is not using any external resources and the functionality of the app is very limited. To optimize performance when scaling this to-do app we have to limit the usage of external resources. For example, we don't need to use jQuery and jQuery UI.

This application took 538 ms to load. There were 15 requests to handle internal resources and 103 KB data retrieved through the network. The total size of the resources is 114 KB. The DOM content loading time was 476 ms.

### Accessibility score: 66

These checks highlight opportunities to improve the accessibility of the web app. Only a subset of accessibility issues can be automatically detected so manual testing is also encouraged.

**Contrast**
 
This is the opportunity to improve the legibility of the content.

* Background and foreground colors do not have a sufficient contrast ratio.

**Names and labels**

This is the opportunity to improve the semantics of the controls in your application. This may enhance the experience for users of assistive technology, like a screen reader.

* Form elements do not have associated labels

### Best Practices score: 86

**Issues:**

* Links to cross-origin destinations are unsafe

* Browser errors were logged to the console

### Progressive Web App 

These checks validate the aspects of a Progressive Web App

**Fast and reliable**

* Page load is fast enough on mobile networks

* Current page does not respond with a 200 when offline

* start_url does not respond with a 200 when offline

**Installable**

* Uses HTTPS

* Does not register a service worker that controls page and start_url

* Web app manifest does not meet the installability requirements

**PWA Optimized**

* Does not redirect HTTP traffic to HTTPS

* Is not configured for a custom splash screen

* Does not set an address-bar theme color

* Content is not sized correctly for the viewport

* Does not have a `<meta name="viewport">` tag with width or `initial-scale`

* Contains some content when JavaScript is not available

* Does not provide a valid `apple-touch-icon`





