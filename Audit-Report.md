The purpose of this report is to compare the performance of a competitor site (http://todolistme.net/) with the to-do app hosted on ... in order to identify what works well and what doesn't if someday we decide to scale the app with the main focus to resources and functionalities.

To perform the audit, we are using the Google Chrome developer tools (Lighthouse).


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


## to-do app

![to-do app lighthouse performance](https://cdn1.imggmi.com/uploads/2019/9/28/16ffebc3666ad2e59d1b5278adb7f98b-full.jpg)







