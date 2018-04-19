package Functions;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.sql.Driver;
import java.util.Properties;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.ie.InternetExplorerDriver;
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.annotations.Test;

public class CommonFunctions {
	public static WebDriver driver;
	
	public static Properties object1;
	
	

	
	
	
	
//Launching driver and URL
	
public static  WebDriver Webdriver(String Browser) {

if(Browser.equals("IE")) {
	
	System.setProperty("webdriver.ie.driver","./drivers/IEDriverServer.exe");
	driver=new InternetExplorerDriver();
	
}if(Browser.equals("Chrome")) {
	
	System.setProperty("webdriver.chrome.driver","./drivers/chromedriver.exe");
	driver=new ChromeDriver();
}
if(Browser.equals("FireFox")) {
	
	System.setProperty("webdriver.gecko.driver","./drivers/geckodriver.exe");
	driver=new FirefoxDriver();

}
return driver;
}

public static void Launchbrowser(String URL){
    driver.get(URL);
	driver.navigate().refresh();
	driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
	driver.manage().window().maximize();
}

// Loading objects from property file

public static void loadObjects() throws FileNotFoundException, IOException {
	
	object1 = new Properties();
	object1.load(new FileInputStream(new File("./ObjectRepository.properties")));
	}



// splitting up the xpath and locators

public static By locatorSplit(String locator) throws InterruptedException
{ Thread.sleep(1000);
	String[] locators = locator.split(" ", 2);
	Object Xpath_value = By.xpath(locators[1]);
	
return (By) Xpath_value;
}



// Clicking any element

public static boolean Clicking_Element(String locator) throws InterruptedException {
	boolean x;
	x= false;
	Thread.sleep(2000);
	
	driver.findElement(locatorSplit(locator)).click();
	x= true;
	return x;
}

public static boolean Entering_Element(String locator, String xy) throws InterruptedException
{ boolean x;
  x= false;
  driver.findElement(locatorSplit(locator)).sendKeys(xy);	
  x= true;
  return x;
	
}


}

