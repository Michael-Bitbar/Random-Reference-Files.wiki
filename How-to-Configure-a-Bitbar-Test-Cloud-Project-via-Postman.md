In this example, we're looking at how to increase the test timeout period for a Bitbar Test Cloud Project without using the web UI. 

**Things You'll Need:**
1. A Bitbar Test Cloud Account
2. A Postman Account
3. Your Bitbar API Access Key – Found under My Account when you're logged into Bitbar Test Cloud
4. Your Bitbar Project ID that you want to configure


[[https://github.com/Michael-Bitbar/Postman/blob/master/1.bmp]]


**Note:** Click on API Access to get your API Access Key


[[https://github.com/Michael-Bitbar/Postman/blob/master/2.bmp]]


**Note:** In this example, the Project ID is the first set of digits in the URL, which is 125564339.
Then in Postman, select POST and enter the API method: https://cloud.testdroid.com/api/v2/projects/125564339/config, which includes the Project ID.

Then, gain Authorization with Basic Auth, by putting your API Access Key into the Username field. The Password field may be left blank.


[[https://github.com/Michael-Bitbar/Postman/blob/master/3.bmp]]


Under Headers, set a parameter for timeout and set a value in seconds. In this example, we’ve set the timeout to 10 minutes or 600 seconds. The default timeout period is 5 minutes.


[[https://github.com/Michael-Bitbar/Postman/blob/master/4.bmp]]


Hit send and you should receive an XML report showing that the timeout has been changed.
[[https://github.com/Michael-Bitbar/Postman/blob/master/5.bmp]]

For more information, please refer to these docs: For more details, please refer to our Project configuration API docs: http://docs.bitbar.com/testing/api/rest-api/#tag-Project
