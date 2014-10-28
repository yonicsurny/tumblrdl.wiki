### FAQ

##### The script fails with a message like `curl_init() function is undefined`
> On Ubuntu, PHP doesn't come with CURL which is used to perform the images donwload in the script. If the script fails with a fatal error claiming that the curl_init() function is undefined then you need to install curl. Running the following command (or similar for other linux distribution) should fix the problem.

> `sudo apt-get install php5-curl`