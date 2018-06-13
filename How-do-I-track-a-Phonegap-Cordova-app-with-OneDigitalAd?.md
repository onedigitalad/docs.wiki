To measure your Phonegap app with OneDigitalAd, you can include the default JavaScript Tracking code in your app pages like below. :


```js
<!-- OneDigitalAd integration -->
    <script type="text/javascript">
      var _odaq = _odaq || [];
      _odaq.push(['setSiteId', 'YOUR SITE ID']);
 _odaq.push(['trackPageView']);
        (function() {
          var oda = document.createElement('script');
          oda.type = 'text/javascript';
          oda.async = true;
          oda.defer = true;
          oda.src = ('https:' == document.location.protocol ? 'https://ssl.onedigitalad.com/oa.js' : 'http://odas.onedigitalad.com/oa.js') ;
          var s = document.getElementsByTagName('script')[0];s.parentNode.insertBefore(oda, s);
        })();
    </script>

<!-- End of OneDigitalAd integration code -->
```