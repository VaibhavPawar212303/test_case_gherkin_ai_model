@authentication @login
Feature: Clippd Scoreboard User Login
  As a user of the Clippd Scoreboard application
  I want to securely sign in to my account through various methods
  So that I can access my personalized dashboard and features.

  Background:
    Given I am on the Clippd sign-in page
# Ui components visibility 
  @regression @ui
  Scenario: Verify the default state and visibility of all elements on the login page
    
    Then I should see the header "Sign in to Scoreboard"
    And I should see the paragraph "Welcome back! Please sign in to continue"

    And I should see the "Sign up with Apple" button is visible
    And I should see the "Sign up with Google" button is visible
    And I should see the "Sign up with Facebook" button is visible

    And the "Email address" input should contain the placeholder text "Enter your email address"
    And the "Password" input should contain the placeholder text "Enter your password"
    And the "Continue" button should be visible

    And I should see the text "Don’t have an account?"
    And I should see a "Sign up" link

    And I should see a "Help" link
    And I should see the "Development mode" banner

# Logo Navigation Tests
  Scenario: Scoreboard logo is displayed
    Then I should see the Scoreboard logo at the top center of the form
    And the logo should contain the text "SCOREBOARD" in dark text
    And the logo should have the tagline "Powered by Clippd" below in smaller text
    And the tagline should be in a lighter gray and pink color

  Scenario: Clicking Scoreboard logo navigates to login page
    When I click on the Scoreboard logo
    Then I should be redirected to the login page


# 1. Functional & Happy Path Scenarios
# ----------------------------------------------------
  @regression @social-login
  Scenario Outline: Successful login initiation using a social media provider [Getting 403 for different provider for login]
    When I click the "Sign in with <Provider>" button
    Then I should be redirected to the <Provider> authentication page

    Examples:
      | Provider |
      | Apple    |
      | Google   |
      | Facebook |

  @smoke @happy-path
  Scenario: Successful end-to-end login with a valid email and password   [this is failed as after login user need to be linked with team]
    When I enter my registered email "vaibhav.pawar+scoreboardcoach001@clippd.io"
    And I click the "Continue" button
    Then I am on the password entry screen with my email pre-filled
    When I enter my correct password
    And I click the "Continue" button
    Then I should be successfully authenticated and redirected to the user dashboard
  
# or section 
  Scenario: Or divider is displayed between social and form options
    Then I should see "or" text between social buttons and form fields

# 2. Validation & Negative Scenarios
# ----------------------------------------------------

  @regression @negative
  Scenario Outline: Verify email validation errors on the initial screen
    When I enter the email "<email>"
    And I click the "Continue" button
    Then I should see an error message "<error_message>"
    And the error message should be announced by screen readers
    And I should remain on the initial sign-in page

    Examples:
      | email                   | error_message                            |
      |                         | "Email address is required."             |
      | invalid-email-format    | "Identifier is invalid."                 |
      | unregistered@clippd.com | "Couldn't find your account."            |
      | valid email             | "password input field should be visible" |

  @regression @negative
  Scenario Outline: Verify password validation errors
    Given I have entered a valid registered email and proceeded to the password screen
    When I enter the password "<password>"
    And I click the "Continue" button
    Then I should see an error message "<error_message>"
    And I should remain on the password entry page

    Examples:
      | password          | error_message                                              |
      | incorrectPassword | "Password is incorrect. Try again, or use another method." |
      |                   | "Enter password."                                          |

  Scenario Outline: Verify password validation errors by adding correct email and invalid password  [need to confirm with blair once]
    Given I have entered a valid registered email and invalid password to the password screen
    And User will shown the password input field again
    And I click the "Continue" button
    Then I should see an error message "<error_message>"
    And I should remain on the password entry page


# Conceptual scenarios for external provider failures

  @regression @negative
  Scenario: Verify graceful failure when a user cancels social login
    Given the social provider will return a "user_cancelled" response
    When I click the "Sign in with Google" button
    Then I should be returned to the sign-in page
    And I should not see an error message

  @regression @negative
  Scenario: Verify graceful failure when social login returns an error
    Given the social provider will return an "authentication_failed" error
    When I click the "Sign in with Google" button
    Then I should be returned to the sign-in page
    And I should see a friendly error message "Could not sign in with Google. Please try again."


# 3. Boundary & Edge Case Scenarios
# ----------------------------------------------------

  @regression @boundary
  Scenario Outline: Verify email field handling of boundary cases
    When I enter the email "<email>"
    And I click the "Continue" button
    Then the system should process the "trimmed_email" and proceed to the password screen

    Examples:
      | email                       | trimmed_email               | description                 |
      | " user.name@clippd.io "     | "user.name@clippd.io"       | Leading/trailing spaces     |
      | "firstname+alias@clippd.io" | "firstname+alias@clippd.io" | Email with special '+' char |

  @regression @boundary
  Scenario: Verify password field case-sensitivity
    Given I have entered a valid registered email "user@clippd.io" whose password is "ValidPass123"
    And I have proceeded to the password screen
    When I enter the password "validpass123"
    And I click the "Continue" button
    Then I should see an error message "Incorrect password. Please try again."


# 4. User Flow & Navigation Scenarios
# ----------------------------------------------------

  @regression @navigation
  Scenario: Verify navigation to the Sign Up page from the initial screen
    When I click the "Sign up" link
    Then I should be redirected to the "Create your account" page

  @regression @navigation
  Scenario: Verify navigation to the Sign Up page from the password screen
    Given I have entered a valid registered email and proceeded to the password screen
    When I click the "Sign up" link
    Then I should be redirected to the "Create your account" page

  @regression @navigation
  Scenario: Verify navigation to the Help page
    When I click the "Help" link
    Then I should be redirected to the support/help page

  @regression @navigation
  Scenario: Verify browser back button functionality
    Given I have entered a valid registered email and proceeded to the password screen
    When I press the 'browsers' back button
    Then I should be on the initial sign-in page

