package wrappers;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.util.List;
import java.util.Properties;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.By;
import org.openqa.selenium.NoSuchElementException;
import org.openqa.selenium.SessionNotCreatedException;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.ie.InternetExplorerDriver;
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

import utilities.Reporter;

public class GenericWrappers {


	//Initializing Web Driver
	public static RemoteWebDriver driver;
	public static Properties prop;

	/**This method is used to launch the browser*/
	public static void invokeApp(String URL, String browser) {

		try {
			if (browser.equalsIgnoreCase("IE")) {

				System.setProperty("webdriver.ie.driver","./drivers/IEDriverServer.exe");
				driver=new InternetExplorerDriver();

			} else if (browser.equalsIgnoreCase("FireFox")) {

				System.setProperty("webdriver.gecko.driver","./drivers/geckodriver.exe");
				driver=new FirefoxDriver();

			}  else if (browser.equalsIgnoreCase("Chrome")){

				System.setProperty("webdriver.chrome.driver","./drivers/chromedriver.exe");
				driver=new ChromeDriver();
			}
		} catch(SessionNotCreatedException e) {
			
			if (browser.equalsIgnoreCase("Chrome")){

				System.setProperty("webdriver.chrome.driver","./drivers/chromedriver_2.32.exe");
				driver=new ChromeDriver();			
			}
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			Reporter.reportStep("Exception occured while loading driver", "FAIL");
		}
		try {
			//Navigating to the URL 
			driver.get(URL);
			driver.navigate().refresh();
			driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
			driver.manage().window().maximize();

		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			Reporter.reportStep("Exception occured while launching browser", "FAIL");
		}
	}

	public static void loadObjects() throws FileNotFoundException, IOException {

		prop = new Properties();
		prop.load(new FileInputStream(new File("./object.properties")));
	}

	/**This method is used to split the locators*/
	public static By locatorSplit(String locator) {

		By returnVal = null;

		try {
			String[] locators = locator.split(" ", 2);

			switch (locators[0]) {

			case "id":
				returnVal = By.id(locators[1]);
				break;

			case "name":
				returnVal = By.name(locators[1]);
				break;

			case "class":
				returnVal = By.className(locators[1]);
				break;

			case "linktext":
				returnVal = By.linkText(locators[1]);
				break;

			case "partiallinktext":
				returnVal = By.partialLinkText(locators[1]);
				break;

			case "tagname":
				returnVal = By.tagName(locators[1]);
				break;

			case "css":
				returnVal = By.cssSelector(locators[1]);
				break;

			case "xpath":
				returnVal = By.xpath(locators[1]);
				break;			
			}
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return returnVal;
	}

	public static boolean clickElementBy(String locator) {
		boolean bReturn = false;

		try {
			Thread.sleep(4000);
			driver.findElement(locatorSplit(locator)).click();
			bReturn = true;
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			Reporter.reportStep("Error while clicking element: "+locator, "FAIL");
		}
		return bReturn;
	}

	public static boolean EnterTextBy(String locator, String value) {
		boolean bReturn = false;

		try {
			driver.findElement(locatorSplit(locator)).clear();
			driver.findElement(locatorSplit(locator)).sendKeys(value);
			bReturn = true;
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			Reporter.reportStep("Exception occured while entering text in the given element: "+locator, "FAIL");
		}
		return bReturn;
	}

	public static String GetTextBy(String locator) {
		String sReturn = "";

		try {
			sReturn = driver.findElement(locatorSplit(locator)).getText();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			Reporter.reportStep("Exception occured while getting text from the given element: "+locator, "FAIL");
		}
		return sReturn;
	}
	
	public static boolean validateElementPresence(String locator) {
		
		driver.manage().timeouts().implicitlyWait(0, TimeUnit.SECONDS); 
	    try {  
	        driver.findElement(locatorSplit(locator));
	        return true;
	        
	    } catch (NoSuchElementException e) {  
	        return false;
	        
	    } finally {  
	        driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);  
	    }
	    
	}
	
	public static boolean waitTillLoadingCompletesBy(String locator) {
		boolean bReturn = false;
		try {
			WebDriverWait wdWait = new WebDriverWait(driver, 60);			
			wdWait.until(ExpectedConditions.elementToBeClickable(locatorSplit(locator)));
			bReturn = true;
			
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			Reporter.reportStep("Exception occured while waiting for the given element: "+locator, "FAIL");
		}
		return bReturn;
	}
	
	public static List<WebElement> findAllElementsBy(String locator){
		
		List<WebElement> allElements = null;
		
		try {
			allElements = driver.findElements(locatorSplit(locator));
		} catch (Exception e) {
			e.printStackTrace();
			Reporter.reportStep("Error while finding all elements with locator: "+locator, "FAIL");
		}
		return allElements;		
	}

}
