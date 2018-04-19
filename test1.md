package Testcases;

import org.testng.annotations.Test;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import Functions.ApplicationFunctions;
import Functions.CommonFunctions;
import Pages.LandingPage;
import Pages.Customer;
import Util.Excel;

import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.DataProvider;

public class Test1 extends ApplicationFunctions {
 
  @Test(dataProvider = "loadData")
	public void EDBFlowMethod(String runTest, String AccountType, String Browser, 
			String URL, String province, String SIN, String PhoneNumber, String GivenName,
			String LastName, String StreetNo, String StreetName, String City, String PostalCode, String DateOfbirth,
			String EmailAddress, String CollectorNumber, String EmploymentInfo, String IncomeSource,
			String TaxResidentOfCanada, String CitizenOfUS, String TaxResidentStatus, String TinNumber,
			String TinOption, String TaxResidentOfOtherCountry, String TaxResidentOf, String tinOption1,
			String tinNumber1, String tinOption2, String tinNumber2, String tinOption3, String tinNumber3,
			String tinOption4, String tinNumber4, String AutoAddress,String Frozen_address, String Username_Yodlee, String Password_Yodlee)
			throws Exception
			{
	  Webdriver(Browser);
	  Launchbrowser(URL);
	  
	new LandingPage()
	.BMO_Debit_Card()
	.Canadian_address()
	.Single_account()
	.Get_Started()
	.Gotit_button()
	.FirstName(GivenName)
	.LastName(LastName)
	.Nextbutton_1();
			
 
 
new Customer()
.FirstName(GivenName)
.LastName(LastName)
.Nextbutton_1();
}
	


 
  @BeforeClass
	public void configMethod1() {

		excelName = "Customer_Multi";
		dataSheetName = "EDB";
  	
  	}	
  
  @DataProvider(name="loadData")

  public Object[][] getData(){



  return Excel.getExcelData(excelName,dataSheetName); 
  }
 
  
}
