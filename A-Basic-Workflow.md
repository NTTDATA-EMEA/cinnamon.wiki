Below is the most basic workflow for automating a BDD scenario. This is already achieved upon generating a template project. Here you see just how easy Cinnamon is to use.

     @google
    Feature: Web
	In order to ...
	As a ...
	I want to ...
  
    Scenario: Valid search returns results
    When I search for "Cinnamon"
    Then I should see results