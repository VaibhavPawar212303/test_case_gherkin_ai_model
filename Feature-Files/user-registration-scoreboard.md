@authentication @registration
Feature: Clippd Scoreboard User Account Creation
  As a new user
  I want to create a new account for the Clippd Scoreboard
  So that I can sign in and access the applications features.

  Background:
    Given I am on the "Create your account" page

# Ui components visibility 
  @regression @ui
  Scenario: Verify the default state and visibility of all elements on the registration page
    Then I should see the header "Create your account"
    And I should see the paragraph "Welcome! Please fill in the details to get started."

    And I should see the "Sign up with Apple" button is visible
    And I should see the "Sign up with Google" button is visible
    And I should see the "Sign up with Facebook" button is visible

    And I should see the "First name" field marked as "Optional"
    And I should see the "Last name" field marked as "Optional"

    And the "Email address" input should contain the placeholder text "Enter your email address"
    And the "Password" input should contain the placeholder text "Enter your password"

    And the "Continue" button should be visible

    And I should see the text "Already have an account?"
    And I should see a "Sign in" link

    And I should see the "Development mode" banner

# Logo Navigation Tests
  Scenario: Scoreboard logo is displayed
    Then I should see the Scoreboard logo at the top center of the form
    And the logo should contain the text "SCOREBOARD" in dark text
    And the logo should have the tagline "Powered by Clippd" below in smaller text
    And the tagline should be in a lighter gray and pink color

  Scenario: Logo styling and positioning
    Then the logo should be centered horizontally
    And there should be appropriate spacing above the logo
    And there should be appropriate spacing between logo and "Create your account" heading

  Scenario: Clicking Scoreboard logo navigates to login page
    When I click on the Scoreboard logo
    Then I should be redirected to the login page

  Scenario: Logo navigation with partially filled form
    Given I enter "John" in the first name field
    And I enter "test@example.com" in the email address field
    When I click on the Scoreboard logo
    Then I should be redirected to the login page
    And the form data should not be saved

  Scenario: Logo navigation after validation error
    Given I enter "invalid-email" in the email address field
    And I enter "Pass123" in the password field
    And I click the "Continue" button
    And I see validation errors
    When I click on the Scoreboard logo
    Then I should be redirected to the login page

  Scenario: Logo remains clickable during form submission
    Given I fill all required fields correctly
    And I click the "Continue" button
    And the form is processing
    When I quickly click on the Scoreboard logo
    Then the navigation should be handled appropriately

  Scenario: Logo keyboard accessibility
    When I navigate to the Scoreboard logo using Tab key
    And I press Enter key
    Then I should be redirected to the login page

  Scenario: Logo hover state                                        ['we don't have it]
    When I hover over the Scoreboard logo
    Then the logo should show a hover state indicating it s clickable
    And the cursor should change to a pointer

# do we have ticket for it ? 
# https://linear.app/clippduk/issue/SCO-169/403-error-after-applegooglefacebook-account-registration-flow-with   [not fixed]

  @regression @social-login
  Scenario Outline: Successful account creation initiation using a social media provider [currently showing the error of 403 after login]
    When I click the "Sign up with <Provider>" button
    Then I should be redirected to the <Provider> authentication page to create an account

    Examples:
      | Provider |
      | Apple    |
      | Google   |
      | Facebook |

# or section 
  Scenario: Or divider is displayed between social and form options
    Then I should see "or" text between social buttons and form fields

# validate first name field 
# First Name Field Tests

  Scenario Outline: First name field accepts valid inputs
    When I enter "<firstName>" in the first name field
    Then the first name field should accept the input

    Examples:
      | firstName                                         |
      | John                                              |
      | María                                             |
      | Jean-Pierre                                       |
      | O Brien                                           |
      | a                                                 |
      | ThisIsAVeryLongFirstNameWith50CharactersExactly12 |
      | 李明                                               |

  Scenario Outline: First name field handles edge cases
    When I enter "<firstName>" in the first name field
    Then the first name field should "<result>"

    Examples:
      | firstName                                                 | result             |
      |                                                           | accept the input   |
      | John123                                                   | accept the input   |
      | John@Smith                                                | accept the input   |
      | <script>alert('test')</script>                            | sanitize the input |
      | ThisIsAnExtremelyLongFirstNameThatExceeds100Characters... | truncate           |

# Last Name Field Tests

  Scenario Outline: Last name field accepts valid inputs
    When I enter "<lastName>" in the last name field
    Then the last name field should accept the input

    Examples:
      | lastName                                           |
      | Smith                                              |
      | García                                             |
      | Van Der Berg                                       |
      | 王                                                 |
      | McDonald                                           |
      | b                                                  |
      | ThisIsAVeryLongLastNameWith50CharactersExactlyHere |

  Scenario Outline: Last name field handles edge cases
    When I enter "<lastName>" in the last name field
    Then the last name field should "<result>"

    Examples:
      | lastName                       | result                |
      |                                | accept the input      |
      | Smith456                       | show validation error |
      | Smith#Jones                    | show validation error |
      | <img src=x onerror=alert(XSS)> | sanitize the input    |
  
# Email Field Tests

  Scenario Outline: Email field accepts valid email formats
    When I enter "<email>" in the email address field
    Then the email field should accept the input

    Examples:
      | email                            |
      | user@example.com                 |
      | firstname.lastname@email.com     |
      | user+tag@example.co.uk           |
      | test_email@subdomain.example.com |
      |                  123@example.com |
      | user@example-hyphen.com          |

  Scenario Outline: Email field rejects invalid formats
    When I enter "<email>" in the email address field
    Then the email field should show validation error

    Examples:
      | email                  |
      | notanemail             |
      | @example.com           |
      | user@                  |
      | user @example.com      |
      | user@.com              |
      | user@example           |
      | user..name@example.com |
      | .user@example.com      |
      | user.@example.com      |
      | user@exam ple.com      |
      | user@example..com      |

  Scenario: Email field is required       [Not working correctly now]
    When I leave the email field empty
    And I click the "Continue" button
    Then I should see an error message for the email field
    And the form should not be submitted

  Scenario: Email field highlighting when all fields are empty     
    Given I am on the account creation page
    And all form fields are empty
    When I click the "Continue" buttonExpected :-
    Then the email field should be highlighted with a red border
    And the password field should also be highlighted with a red border
    But no alert messages should be displayed
    And no error text should appear below the fields
    And the cursor focus moves to the email field

  Scenario: Email field highlighting with invalid email format      
    Given I am on the account creation page
    When I enter "invalidemail" in the email address field
    And I enter "ValidPass123!" in the password field
    And I click the "Continue" buttonExpected :-
    Then only the email field should be highlighted with a red border
    And error message text should appear below the email field
    But no alert messages should be displayed
    And no error text should appear below the fields
    And the cursor focus moves to the email field
  
# Password Field Tests
# password filed is not working correclty to validate and check the meet requirements criteria 

  Scenario: Password field shows/hides password toggle
    Then I should see a password visibility toggle icon (eye icon) on the right side
    And the toggle icon should be gray
    When I enter "MyPassword123!" in the password field
    And I click the password visibility toggle
    Then the password should be visible as plain text
    And the eye icon should change to indicate password is visible
    When I click the password visibility toggle again
    Then the password should be hidden
    And the eye icon should return to its original state

  Scenario: Password visibility toggle positioning
    Then the password visibility toggle should be inside the password field
    And the toggle should be aligned to the right edge
    And the toggle should not overlap with typed text

  Scenario Outline: Password field accepts various inputs
    When I enter "<password>" in the password field
    Then the password field should accept the input

    Examples:
      | password                                                |
      | SimplePass123                                           |
      | C0mpl3x!P@ssw0rd                                        |
      |                                                12345678 |
      | abcdefgh                                                |
      | UPPERCASE                                               |
      | ThisIsAVeryLongPasswordThatMightExceedTypicalLimits123! |

  Scenario: Password field shows green tick for valid password
    Given I am on the account creation page
    When I click on the password field
    And I enter "ScoreboardUser2025" in the password field
    Then a green tick icon should appear inside or near the password field
    And the tick should indicate the password meets all requirements
    And the green tick should remain visible as long as the password is valid
    And the password visibility toggle should still be accessible

  Scenario: Password validation state changes
    Given I am on the account creation page
    When I enter "123" in the password field
    Then no green tick should appear
    And the field might show a neutral or invalid state
    When I change the password to "ScoreboardUser2025"
    Then a green tick should appear immediately
    And the tick should be clearly visible in green color
    When I delete characters making it "Valid"
    Then the green tick should disappear
    And the field should return to neutral/invalid state

  Scenario: Password validation with visibility toggle
    Given I am on the account creation page
    When I enter "SecurePass456!" in the password field
    Then a green tick should appear
    When I click the password visibility toggle to show password
    Then the green tick should remain visible
    And both the tick and eye icon should be displayed correctly
    When I toggle password visibility back to hidden
    Then the green tick should still be displayed

  Scenario: Password field is required
    When I leave the password field empty
    And I click the "Continue" button
    Then I should see an error message "Your password must contain 8 or more characters." for the password field
    And the form should not be submitted

# create the account with all fields     

  Scenario Outline: Successful account creation with valid user details
    When I enter "<first_name>" in the "First name" field
    And I enter "<last_name>" in the "Last name" field
    And I enter a new unique email in the "Email address" field
    And I enter a strong password "ValidPass123!" in the "Password" field
    And I click the "Continue" button
    Then my account should be created successfully
    And I should be automatically logged in and redirected to the user dashboard

    Examples:
      | description                | first_name | last_name | email                                      | password           |
      | Using all available fields | Vaibhav    | Pawar     | vaibhav.pawar+ScoreBoardCoach001@clippd.io | ScoreboardUser2025 |
      | Using all available fields | Vaibhav    | Pawar     | vaibhav.pawar+ScoreBoardCoach002@clippd.io | ScoreboardUser2025 |
