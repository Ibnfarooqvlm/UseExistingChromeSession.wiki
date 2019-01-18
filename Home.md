Launch the Chrome browser like this:

./Google\ Chrome -remote-debugging-port=9014 --user-data-dir="/Users/ahamedabdulrahman/MyData/ChromeTestProfile"

where,
--user-data-dir = denotes the path where the chrome profile will be saved. Mentioning this path is necessary but it has got nothing to do with our code.

Port 9014 = We shall give any 4 digit port as we wish.

The webdriver code should look like this:<br/><br/>
`WebDriverManager.chromedriver().setup();`<br/>
`ChromeOptions chromeOptions = new ChromeOptions();`<br/>
`chromeOptions.setExperimentalOption("debuggerAddress", "localhost:9014");`<br/>
`driver = new ChromeDriver(chromeOptions);`


