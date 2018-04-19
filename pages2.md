package Pages;

import Functions.ApplicationFunctions;

public class LandingPage extends ApplicationFunctions {
	
	public LandingPage BMO_Debit_Card() throws InterruptedException {
	
		Clicking_Element(object1.getProperty("BMO_Debit_Card"));
		return this;
}
	public LandingPage Canadian_address() throws InterruptedException {
		
		Clicking_Element(object1.getProperty("Canadian_address"));
		return this;
	}
	
	public LandingPage Single_account() throws InterruptedException {
		Clicking_Element(object1.getProperty("Single_account"));
		return this;
	}
	public LandingPage Get_Started() throws InterruptedException {
		Clicking_Element(object1.getProperty("Get_Started"));
		return this;
	}
	public LandingPage Gotit_button() throws InterruptedException{
		Clicking_Element(object1.getProperty("Gotit_button"));
		return this;
	}
	

		public LandingPage FirstName(String GivenName) throws InterruptedException {
			
			Entering_Element(object1.getProperty("First_name"),GivenName);
			return this;
	}
		public LandingPage LastName(String LastName) throws InterruptedException {
		
			Entering_Element(object1.getProperty("Last_name"), LastName);
			
			return this;
	}
	public LandingPage Nextbutton_1() throws InterruptedException {
		
		Clicking_Element(object1.getProperty("Nextbutton_1"));
		return this;
	}
	}


