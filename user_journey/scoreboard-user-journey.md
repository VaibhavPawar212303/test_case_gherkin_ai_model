@user_journey
Feature: Scoreboard End-to-End User Journey
  As a new Scoreboard user
  I want to go through the complete process from login to package selection and payment
  So that I can start using the platform features

  # Registration Journey
  @registration
  Scenario: New user registration with social media
    Given I am on the "Create your account" page
    Then I should see the Scoreboard logo at the top center
    And I should see the header "Create your account"
    And I should see the paragraph "Welcome! Please fill in the details to get started."
    When I click the "Sign up with Google" button
    Then I should be redirected to Google authentication
    And I should be returned with Google profile information
    And I should be redirected to the team assignment page

  @registration
  Scenario: New user registration with email
    Given I am on the "Create your account" page
    Then I should see all registration form fields:
      | field          | required | placeholder                  |
      | First name     | no       | Enter your first name       |
      | Last name      | no       | Enter your last name        |
      | Email address  | yes      | Enter your email address    |
      | Password       | yes      | Enter your password         |
    And "First name" field should be marked as "Optional"
    And "Last name" field should be marked as "Optional"
    When I enter "John" in the first name field
    And I enter "Doe" in the last name field
    And I enter "john.doe@example.com" in the email address field
    And I enter "SecurePass123!" in the password field
    And I click the "Continue" button
    Then I should be successfully registered
    And I should be redirected to the team assignment page

  @team_assignment @support
  Scenario: Request team access when team not found
    Given I am on the team assignment page
    When I cannot find my team in the dropdown
    And I click "Can't find your team?"
    Then I should see a support form with the following fields:
      | field           | required |
      | Team Name       | yes      |
      | Coach Name      | yes      |
      | Contact Email   | yes      |
      | Additional Info | no       |
    When I fill in the support form with valid details
    And I submit the form
    Then I should see a confirmation message
    And support team should receive the access request

  @team_assignment @error
  Scenario: Handle team assignment errors
    Given I am on the team assignment page
    When there is an error loading the team list
    Then I should see an error message
    And I should see a "Retry" button
    When I click "Retry"
    Then the team list should reload

  # Complete End-to-End User Journey Flow
  @registration @team_assignment @complete_flow @package_selection @payment
  Scenario: Complete user journey from registration through checkout
    Given I complete the registration process with valid details
    Then I should be redirected to the team assignment page
    When I am on the team assignment page
    Then I should see "Select Your Team" header
    And I should see the following team assignment elements:
      | element                     |
      | Team search field          |
      | Available teams dropdown   |
      | Help link                  |
      | Continue button            |
    When I select "Women's Team" from the dropdown
    And I click "Continue"
    Then I should see a success message "Team assigned successfully"
    And I should be redirected to the welcome page for package selection
    When I am on the welcome page
    Then I should see "Welcome to the 2025/26 Season!"
    And I should see pricing cards for Standard and Pro packages
    When I click "Choose Pro" button
    Then I should be directed to the package selection page
    When I complete package selection with the following:
      | Package | Add-ons                     | Total    |
      | Pro     | Tournament Live Scoring (2) | $1140.00 |
    And I proceed to payment
    And I complete the payment process
    Then I should see a payment confirmation message
    And I should be redirected to the platform dashboard

  @team_assignment @verification
  Scenario: Verify team assignment before proceeding
    Given I have selected "Women's Team" on the assignment page
    Then I should see team details:
      | detail            | value         |
      | Team Name         | Women's Team  |
      | Team Type         | Women's       |
      | Access Level      | Pending       |
    When I click "Continue"
    Then my account should be linked to "Women's Team"
    And I should be redirected to the welcome page

  @team_assignment @multiple_teams
  Scenario: Handle multiple team assignments
    Given I am on the team assignment page
    When I see multiple teams available
    Then each team should show:
      | information        |
      | Team name         |
      | Team type         |
      | Location          |
      | Current members   |
    And I should only be able to select one team
    When I select different teams
    Then previously selected team should be deselected

  @registration @validation
  Scenario: Registration form validation
    Given I am on the "Create your account" page
    When I leave all fields empty and click "Continue"
    Then I should see "Email address is required" error
    And I should see "Password is required" error
    When I enter "invalid-email" in the email address field
    Then I should see "Please enter a valid email address" error
    When I enter "weak" in the password field
    Then I should see password strength requirements

  @registration @navigation
  Scenario: Registration page navigation
    Given I am on the "Create your account" page
    Then I should see "Already have an account? Sign in" link
    When I click on "Sign in" link
    Then I should be redirected to the login page
    And I should see "Sign in to Scoreboard"

  @registration @ui
  Scenario: Registration form UI elements
    Given I am on the "Create your account" page
    Then all form fields should have gray borders
    And all form fields should have rounded corners
    And the "Continue" button should have dark gray background
    And I should see the "Development mode" banner
    When I focus on a form field
    Then it should show a focus indicator
    And the border color should change

  # Welcome Page After Team Assignment
  @welcome @post_assignment
  Scenario: Access welcome page after team assignment
    Given I have successfully completed team assignment
    When I am redirected to the welcome page for 2025/26 Season
    Then I should see "Welcome to the 2025/26 Season!"
    And I should see pricing cards for Standard and Pro packages
    When I view the "NEW: Advanced Analytics in the Pro Package" section
    Then I should see detailed analytics features
    When I click "Choose Pro" button
    Then I should be directed to the package selection page

  # Package Selection and Add-ons Journey
  Scenario: Select package and customize with add-ons
    Given I am on the package selection page
    When I select "Women's Team" from the dropdown
    And I choose "Pro" package
    Then I should see "Women's Team - Scoreboard Pro Package" in Order Summary
    And I should see "$545.00" as the Amount Due
    When I proceed to Add-ons
    Then I should see Tournament Live Scoring option
    And I should see Clippd App option
    When I add 2 Tournament Live Scoring events
    Then I should see the discounted price of $595 in the summary
    When I proceed to Billing Information
    Then I should see the payment method options

  # Billing Information Journey
  Scenario: Complete billing information
    Given I am on the billing information page
    When I select "Card" payment method
    Then I should see card information fields
    When I enter the following card details:
      | field         | value             |
      | Card number   | 4242424242424242  |
      | Expiry date   | 12/25             |
      | Security code | 123               |
    And I select "India" as the country
    And I select "No" for tax exempt status
    And I check the terms acceptance checkbox
    And I click "Next Step"
    Then I should proceed to the final payment step

  # Payment Journey
  Scenario: Complete payment and access platform
    Given I am on the payment confirmation page
    Then I should see the final order summary:
      | item                           | amount  |
      | Pro Package                    | $545.00 |
      | Tournament Live Scoring (2)    | $595.00 |
      | Sales Tax                      | $0.00   |
      | Total Amount Due               | $1140.00|
    When I click "Pay $1140.00"
    Then I should see a payment confirmation message
    And I should receive a confirmation email
    And I should be redirected to the platform dashboard

  # Error Handling Scenarios
  Scenario: Handle payment decline
    Given I am on the payment confirmation page
    When I enter declined card details
    And I click the payment button
    Then I should see a payment declined message
    And I should be able to try another payment method

  # Back Navigation
  Scenario: Navigate back through checkout steps
    Given I am on the billing information page
    When I click the "Back" button
    Then I should return to the Add-ons page
    When I click the "Back" button
    Then I should return to the package selection page
    When I click "Exit to pricing page"
    Then I should return to the main pricing page

  # Promotional Code Journey
  Scenario: Apply promotional code during checkout
    Given I am on the payment confirmation page
    When I click "Have a promotional code?"
    And I enter a valid promotional code
    Then the order summary should update with the discount
    And the final amount should reflect the discount

  # Team Access Journey
  Scenario: Set up team access after payment
    Given I have completed the payment process
    Then I should be able to access the team management section
    And I should be able to invite team members
    And team members should receive invitation emails

  # Mobile Journey
  Scenario Outline: Complete purchase on different devices
    Given I am using a "<device>" device
    When I complete the entire purchase flow
    Then all elements should be properly displayed
    And all interactions should work correctly
    And I should be able to complete the purchase

    Examples:
      | device       |
      | Mobile Phone |
      | Tablet       |
      | Desktop      |

  # Session Management
  Scenario: Handle session timeout during checkout
    Given I am inactive for the session timeout period
    When I try to proceed to the next step
    Then I should see a session timeout message
    And I should be able to resume my purchase after logging in again
