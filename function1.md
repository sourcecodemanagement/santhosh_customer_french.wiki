package Functions;

import org.testng.annotations.Test;

import Util.Excel;


//import utilities.GetDataFromExcel;

import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.DataProvider;
import org.testng.annotations.BeforeClass;

import java.io.FileNotFoundException;
import java.io.IOException;

import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeSuite;
import org.testng.annotations.AfterSuite;

public class ApplicationFunctions extends CommonFunctions {
	
	protected String dataSheetName = null;
	protected String excelName = null;
	
	 @DataProvider(name="sanity")

	  public Object[][] getData(){



	  return Excel.getExcelData(excelName,dataSheetName); 
	  }
	@BeforeSuite
	
	public void load() throws FileNotFoundException, IOException {
		System.out.print("before suite");
		loadObjects();
		System.out.print("objects are loaded");
		}
	
	

	/*@AfterMethod
	public void closeBrowser() {
		System.out.print("after method");

		driver.close();
	}*/

	

}
