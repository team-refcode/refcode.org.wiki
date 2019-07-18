For security reasons, browsers do not allow you to use Javascript to retrieve local files. Since the Pattern Library uses Javascript to load all the different components, it will not work if you simply open the file on your computer, since the browswer will detect that your protocol starts with `file://` which indicates a local file. 

In order to get around this you will need to set up a local webserver on your computer and open it using the URL `http://localhost:900/`. This can be done fairly easily using a `terminal` or `command prompt`. Once you have set up the webserver to run in your working directory, you can access your website through the local webserver at http://localhost:8000/ in your browser. 

The steps to set up the local webserver are as follows:
1. Open your **terminal**. 
1. Navigate to your working directory using the `cd` command (change directory) followed by the full path to your working directory. So for example, you might run the following command if you are on MacOS and your username is `brenton`: 
  `/Users/brenton/Documents/GitHub/refcode.org`
1. Run the following command:
  `php -S localhost:8000`

As long as that terminal is open, a local webserver will serve the files from that directory at http://localhost:8000/ (on your computer only) which you can access in your browser. You can exit the local webserver by closing the terminal.