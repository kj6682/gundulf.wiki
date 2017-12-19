
This lead me to change the webpack config file in order to have just one config : 
https://blog.flennik.com/the-fine-art-of-the-webpack-2-config-dc4d19d7f172

This gave me the idea of using a variable for devserver : 
http://developmentnow.com/2016/07/13/webpack-injecting-server-urls/

This is the reference for treating the environment variables : 
https://webpack.js.org/plugins/environment-plugin/

Now I can use the webpack devserver to develop the front easily (no matter the exception created by thymeleaf).
Starting so many vm in dev is still quite awkward though.
