To add a search functionality to our website, we used [Swiftype](https://swiftype.com/).

Swiftype crawls your website collecting the text of each page. It stores your information and creates an API for you to pull search results from. To embed search results on our website we used to following script, provided by Swiftype:

    <script type="text/javascript">
      (function(w,d,t,u,n,s,e){w['SwiftypeObject']=n;w[n]=w[n]||function(){
      (w[n].q=w[n].q||[]).push(arguments);};s=d.createElement(t);
      e=d.getElementsByTagName(t)[0];s.async=1;s.src=u;e.parentNode.insertBefore(s,e);
      })(window,document,'script','//s.swiftypecdn.com/install/v2/st.js','_st');
      _st('install','BuTxYQzkcSMz_4wRq732','2.0.0');
    </script>

***

Next: [Tools Used](https://github.com/DavidBarron/cs373-idb/wiki/Tools-Used)