Below is the most basic workflow for automating a BDD scenario. This is already achieved as an example upon generating a template project. Here you see just how easy Cinnamon is to use.

BDD Scenario

     @google
    Feature: Google Search
	    
    Scenario: Valid search returns results
       When I search for "Cinnamon"
       Then I should see results

Step Definition

    public class GoogleStepDef{
    
        private final GooglePage googlePage;
        
        @Inject
        public GoogleStepDef(final GooglePage googlePage){
            this.googlePage = googlePage;
        }

        @When("^I search for (*.?)
        public void i_search_for(String searchTerm){
            googlePage.search(searchTerm);
        }
    }

Page Object

    public class GooglePage{
    
        @FindBy(id = searchInputId)
        PageElement searchInput;
        @FindBy(id = searchButtonId)
        PageElement searchButton;
    
        public void enterSearchTerm(String searchTerm){
            searchInput.waitUntil(displayed).typeText(searchTerm);
        }

        public void clickSearchButton(){
            searchButton.click();
        }
    } 