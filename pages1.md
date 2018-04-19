package Pages;

import com.automation.selenium.ObjectRepository;

import Functions.ApplicationFunctions;

public class Customer extends ApplicationFunctions {

	public Customer FirstName(String GivenName) throws InterruptedException {
		
		Entering_Element(object1.getProperty("First_name"),GivenName);
		return this;
}
	public Customer LastName(String LastName) throws InterruptedException {
	
		Entering_Element(object1.getProperty("Last_name"), LastName);
		
		return this;
}
public Customer Nextbutton_1() throws InterruptedException {
	
	Clicking_Element(object1.getProperty("Nextbutton_1"));
	return this;
}
	
	
}
