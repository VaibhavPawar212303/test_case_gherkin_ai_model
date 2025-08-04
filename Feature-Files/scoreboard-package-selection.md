@checkout @packages
Feature: Scoreboard Package Selection and Checkout
  As a potential Scoreboard user
  I want to select and review my chosen package
  So that I can proceed with the purchase process

  Background:
    Given I am on the package selection page

  # Common Elements
  Scenario: Verify checkout page structure
    Then I should see the Scoreboard logo at the top
    And I should see the following checkout steps:
      | step                  | number |
      | Choose Package        | 1      |
      | Add-ons               | 2      |
      | Billing Information   | 3      |
      | Payment               | 4      |
    And I should see "Exit to pricing page" link
    And I should see "Compare packages" link
    And I should see the "Next Step" button

  # Order Summary Section
  Scenario: Verify order summary section
    Then I should see the "Order Summary" section
    And I should see "You have the option to invite someone else within your organization to pay later"
    And I should see "If someone else is responsible for payment" message
    And I should see "Sales Tax" with "To be calculated at checkout"
    And I should see "Have a promotional code?" option
    And I should see package expiry information for July 31, 2026

  # Entry Package Selection
  Scenario: Select Entry Package
    When I select "Women's Team" from the dropdown
    And I choose "Entry" package
    Then I should see "Women's Team - Scoreboard Entry Package" in Order Summary
    And I should see "$0.00" as the Amount Due
    And I should see "$0.00" for Sales Tax
    And the "Next Step" button should be enabled

  # Pro Package Selection
  Scenario: Select Pro Package
    When I select "Women's Team" from the dropdown
    And I choose "Pro" package
    Then I should see "Women's Team - Scoreboard Pro Package" in Order Summary
    And I should see "$545.00" as the Amount Due
    And I should see "$0.00" for Sales Tax
    And the "Next Step" button should be enabled

  # Standard Package Selection
  Scenario: Select Standard Package
    When I select "Women's Team" from the dropdown
    And I choose "Standard" package
    Then I should see "Women's Team - Scoreboard Standard Package" in Order Summary
    And I should see "$195.00" as the Amount Due
    And I should see "$0.00" for Sales Tax
    And the "Next Step" button should be enabled

  # Package Change Scenarios
  Scenario Outline: Change between packages
    When I select "Women's Team" from the dropdown
    And I choose "<initial_package>" package
    And I switch to "<new_package>" package
    Then I should see "Women's Team - Scoreboard <new_package> Package" in Order Summary
    And I should see "<price>" as the Amount Due

    Examples:
      | initial_package | new_package | price   |
      | Entry          | Pro         | $545.00 |
      | Entry          | Standard    | $195.00 |
      | Pro            | Standard    | $195.00 |
      | Pro            | Entry       | $0.00   |
      | Standard       | Pro         | $545.00 |
      | Standard       | Entry       | $0.00   |

  # Promotional Code
  Scenario: Verify promotional code functionality
    When I click on "Have a promotional code?"
    Then I should see a promotional code input field
    And I should see an apply button

  # Navigation
  Scenario: Verify navigation between steps
    When I click the "Next Step" button
    Then I should be taken to the Add-ons step
    When I click "Exit to pricing page"
    Then I should return to the main pricing page

  # Error Handling
  [not valid testcase]
  Scenario: Verify form validation
    When I try to proceed without selecting a package
    Then I should see an error message
    And the "Next Step" button should be disabled

  # Package Information
  Scenario: Verify package information display
    Then I should see "Choose from our Pro, Standard and Entry packages to suit the needs of your program"
    And I should see a dropdown for team selection
    And I should see package access period information
    And I should see Clippd renewal information

  # Team Selection
  Scenario: Verify team selection functionality
    When I click on the team selection dropdown
    Then I should see available team options
    When I select a different team
    Then the Order Summary should update with the selected team name

@checkout @payment
Feature: Scoreboard Payment Flow
  As a Scoreboard user
  I want to complete the payment process for my selected package
  So that I can access the platform features

  Background:
    Given I have selected a package and am in the checkout flow

  # Add-ons Section
  Scenario: Verify add-ons page structure
    When I am on the Add-ons page
    Then I should see "Customize your package with add-ons" message
    And I should see the following add-ons:
      | add-on                    | price          |
      | Tournament Live Scoring   | $395 per event |
      | Clippd App                | $2,440 per team|

  Scenario: Tournament Live Scoring add-on
    When I view the Tournament Live Scoring add-on
    Then I should see the Tournament Live Scoring logo
    And I should see "$395 per event" pricing
    And I should see "Add 2 events for $595 and save $195 instantly!" offer
    And I should see quantity adjustment controls
    And the minimum quantity should be 0

  Scenario: Clippd App add-on
    When I view the Clippd App add-on
    Then I should see the Clippd logo
    And I should see "$2,440 per team" pricing
    And I should see "Detailed shot-level analysis for optimized practice"
    And I should see "Find out more" and "book a demo" links
    And I should see "Add Women's Clippd Plan" button

  # Billing Information Section
  Scenario: Verify billing information page structure
    When I am on the Billing Information page
    Then I should see payment method options:
      | method         |
      | Card           |
      | Pay via Invoice|
    And I should see card information fields
    And I should see country selection
    And I should see tax status options

  Scenario: Credit card information entry
    When I select "Card" payment method
    Then I should see the following fields:
      | field          | placeholder     |
      | Card number    | 1234 1234 1234 1234 |
      | Expiry date    | MM/YY           |
      | Security code  | CVC             |
    And I should see supported card logos
    And I should see country dropdown with "India" selected

  Scenario: Tax status selection
    Then I should see "Tax status" section
    And I should see "Please tell us if you are exempt from paying sales tax."
    And I should see the following options:
      | option |
      | Yes    |
      | No     |
    And "No" should be selected by default

  Scenario: Terms acceptance
    Then I should see terms acceptance checkbox
    And I should see links to "Terms of Service" and "Privacy Policy"
    And the checkbox text should include "on behalf of my team"

  # Payment Finalization
  Scenario: Order summary throughout checkout
    Then the Order Summary should show:
      | item                      | amount |
      | Package Selected          | $0.00  |
      | Sales Tax                 | $0.00  |
      | Amount Due                | $0.00  |
    And I should see package access period information
    And I should see promotional code option

  # Navigation and Validation
  Scenario: Payment flow navigation
    Then I should see "Back" button on each page
    And I should see "Next Step" button
    And I should see the progress indicator with 4 steps

  Scenario: Required field validation
    When I try to proceed without filling required fields
    Then I should see validation errors
    And the "Next Step" button should be disabled

  # Add-on Price Updates
  Scenario: Verify add-on price calculations
    When I add 1 Tournament Live Scoring event
    Then the Order Summary should update with the additional $395
    When I add 2 Tournament Live Scoring events
    Then I should see the discounted price of $595
    When I add the Clippd App
    Then the Order Summary should update with the additional $2,440

  # Payment Completion
  Scenario: Complete payment flow
    Given I have filled in all required billing information
    When I click "Pay $0.00"
    Then I should see a payment confirmation
    And I should receive a confirmation email
    And I should be redirected to the platform dashboard

  # Error Handling
  Scenario: Handle payment errors
    When there is an error processing the payment
    Then I should see an error message
    And I should be able to retry the payment
    And my entered information should be preserved

  # Promotional Code
  Scenario: Apply promotional code
    When I click "Have a promotional code?"
    Then I should see a promotional code input field
    When I enter a valid promotional code
    Then the Order Summary should update with the discount
    When I enter an invalid promotional code
    Then I should see an error message

