#Functional testing

Functional testing is an essential part of web application development, especially for those who prefer "a faster" solution for ensuring a quality software. Depending on what has to be achieved, there are a number of tools that allow us to perform tests, and some of them can be found [here](http://www.opensourcetesting.org/functional.php).

The key tool for our project, used for testing, is Selenium. As it can be noticed, some of the tools that are mentioned previously, use Selenium features, which means that Selenium itself is very powerful.



#Testing with Selenium

Selenium is a software testing framework designed for web applications. Selenium provides a record/playback tool for authoring tests. Another advantage is a feature that exports test cases in various programming languages, depending on a need of a tester. Selenium has a support for almost all popular browsers, but in our case it will be used Firefox add-on (Selenium IDE).


#Let's start with testing
##Installation

To test the application, it is needed:

1. Selenium (IDE) - Firefox add-on;
2. Selenium Server;
3. Maven [dependency](http://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-firefox-driver/2.33.0) for firefox driver.

Installation and other documentation about Selenium is available [here](http://docs.seleniumhq.org/).



##Test cases

*Note*: Test code is located in OSSA project (src/test/java/selenium package).

###"Add programme" feature

The best approach for testing is to use Selenium IDE for recording. Playback will be performed directly from the code of the application. Here is some testing code:

```
@BeforeClass
	public void setUp() throws Exception {
		selenium = new DefaultSelenium("localhost", 4444, "*firefox",
				"http://localhost:8080/ossa/login");
		selenium.start();
	}

	@Test
	public void testT() throws Exception {
		selenium.open("/ossa/login");
		selenium.type("id=username", "biljana");
		selenium.type("id=password", "biljana");
		selenium.click("css=input.full-bt");
		selenium.waitForPageToLoad("4000");
		selenium.click("link=Faculty");
		selenium.click("link=Add Faculty");
		selenium.waitForPageToLoad("4000");
		selenium.type("id=name", "Faculty of Smth");
		selenium.type("id=abbreviation", "FSmth");
		selenium.click("css=input.bt.orange");
		selenium.waitForPageToLoad("4000");
		selenium.click("link=Close");
		selenium.waitForPageToLoad("4000");
		selenium.click("id=logout");
		selenium.waitForPageToLoad("4000");

	}

	@AfterClass
	public void tearDown() {
		selenium.stop();
	}
```
In setUp() method we have to declare what is the start point for the testing, a port, the browser. Once this is done,  that we will start Selenium Server from the application. 

testT() represents test case that was recorded using Selenium IDE.

tearDown() is used to stop Selenium Server.



##How to handle applications that use AJAX?

The main issue with AJAX applications is that, when we run tests designed with Selenium IDE or our application, it does not wait for AJAX content of a certain page. Because of that, we need to add manually a new command in our test case to resolve a problem (before the content that are handled using AJAX). Therefore, the key commands are those that start with *wait*.

###AJAX example

```
@BeforeClass
	public void setUp() throws Exception {
		selenium = new DefaultSelenium("localhost", 4444, "*firefox",
				"http://jumpstart.doublenegative.com.au");
		selenium.start();
	}

	@Test
	public void testAjaxTestCase1() throws InterruptedException {
		selenium.open("/jumpstart/examples/ajax/form");
		selenium.type("id=firstName", "Biljana");
		selenium.type("id=lastName", "Stanic");
		selenium.click("id=birthday-trigger");
		for (int second = 0;; second++) {
			if (second >= 60)
				fail("timeout");
			try {
				if (selenium.isElementPresent("css=td.selected."))
					break;
			} catch (Exception e) {
			}
			Thread.sleep(1000);
		}

		selenium.click("css=td.selected.");
		selenium.click("css=td.selected.");
		selenium.click("css=div.eg");
		selenium.click("css=input[type=\"submit\"]");
	}

	@AfterClass
	public void tearDown() {
		selenium.stop();
	}
```


In this case, it is used waitForElementPresent (). It has waiting time and if after that nothing happens on our page, that simply means that we do not have the new content on that page, or we need to try to add some other command with *wait* prefix. 


#Problems with Selenium and Firefox versions

New users can experience some problems when running test cases from the application. The most common problem is related to a Firefox version. It is a good choice to use Firefox v21, because v22 have bugs with the newest version of Selenium IDE.

_NOTE: The project has not been maintained since 2013._