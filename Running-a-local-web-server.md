In order to view PHP files locally, you will need to set up a PHP server on your computer. This can be done fairly easily using a `terminal` or `command prompt`. Once you have set up the PHP server to run in your working directory, you can access your website through the PHP server at http://localhost:8000/ in your browser. 

The steps to set up the PHP server are as follows:
1. Open your terminal or command prompt. 
1. Navigate to your working directory using the `cd` command (change directory) followed by the full path to your working directory. So for example, you might run the following command if you are on MacOS and your username is `brenton`: 
  `/Users/brenton/Documents/GitHub/refcode.org`
1. Run the following command:
  `php -S localhost:8000`

As long as that terminal is open, a PHP server will serve the files from that directory at http://localhost:8000/ which you can access in your browser. You can exit the PHP server by closing the terminal.