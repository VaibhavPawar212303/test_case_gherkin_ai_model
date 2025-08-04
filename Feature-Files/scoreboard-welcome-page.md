@pricing @welcome
Feature: Scoreboard 2025/26 Season Welcome Page
  As a potential Scoreboard user
  I want to view and compare different pricing packages
  So that I can choose the plan that best suits my needs

  # Description:
  # The welcome page serves as the main entry point for the 2025/26 Season,
  # showcasing pricing packages, features, and analytics capabilities.
  # The page is divided into distinct sections:
  # 1. Header with welcome message
  # 2. Pricing cards for Standard and Pro packages
  # 3. Advanced Analytics showcase
  # 4. Standard Package details
  # 5. FAQ section
  # 6. Bottom section with support options

  Background:
    Given I am on the Scoreboard welcome page for 2025/26 Season

  # need to add the test case for nav-bar  

  # Header Section
  # Description: Top section with season welcome message and navigation buttons
  # - Main heading announcing the 2025/26 Season
  # - Subheading explaining the value proposition
  # - Two prominent action buttons [View Features View FAQs]
  
  Scenario: Verify welcome page header content
    Then I should see the heading "Welcome to the 2025/26 Season!"
    And I should see the subheading about powerful analytics and live scoring
    And I should see "View Features" and "View Info" buttons

  Scenario: Verify header styling and layout
    Then the heading should be in large, bold text
    And the subheading should be properly aligned below the heading
    And the buttons should be centered and equally spaced
    And the header section should have adequate spacing from pricing cards

  Scenario: Verify Click on View Features and View FAQs button
    Given I am on the pricing page
    When I click on the "View Features" button
    Then I should be navigated to the Features section
    And the Features section should be visible
    When I click on the "View FAQs" button
    Then I should be navigated to the FAQs section
    And the FAQs section should be visible

  # Pricing Cards Section
  # Description: Two main pricing options presented side by side
  # - Standard package ($195/year) for basic scoring and management
  # - Pro package ($545/year) with advanced analytics
  # - Clear feature lists and action buttons
  # - Visual distinction between packages

  Scenario: Verify Standard package details
    Then I should see the "Standard" package card
    And I should see the price "$195 per year"
    And I should see "Choose Standard" button
    And I should see the following Standard features:
      | feature                                               |
      | Coach Portal access                                   |
      | Roster & event management                             |
      | Enhance practice and qualifying with scoreboard links |
      | Season Summary stats                                  |

  Scenario: Verify Standard package visual elements
    Then the Standard package card should have a white background
    And the features should be marked with checkmark icons
    And the price should be prominently displayed
    And the "Choose Standard" button should have proper styling

  Scenario: Verify Pro package details
    Then I should see the "Pro" package card
    And I should see the price "$545 per year"
    And I should see "Choose Pro" button with blue highlighting
    And I should see "NEW" tag for advanced analytics
    And I should see the following Pro features:
      | feature                                                                   |
      | Coach Portal access                                                       |
      | Roster & event management                                                 |
      | Uncover season trends with with full suite of team and player analytics   |
      | Make informed decisions with 2+ years of stats                            |
      | Plan smarter with course and tournament stats                             |
      | Enhanced practice and qualifying drills                                   |

  Scenario: Verify Pro package visual elements
    Then the Pro package card should have a white background
    And the "NEW" tag should be prominently displayed
    And the features should be marked with blue checkmark icons
    And the "Choose Pro" button should have blue highlighting

  # Advanced Analytics Section
  # Description: Detailed showcase of Pro package analytics features
  # - Interactive expandable sections
  # - Dashboard preview image
  # - Detailed feature explanations

  # in between this 2 section we have entry secton as well with continue with entry button 
  # entry button flow is not added in testcase 

  Scenario: Verify Advanced Analytics section content
    When I view the "NEW: Advanced Analytics in the Pro Package" section
    Then I should see analytics dashboard preview image
    And I should see expandable sections for:
      | section                 |
      | Weather Access          |
      | Holistic Squad Overview |
      | Momentum                |
      | In Competition          |
      | Comeback Rounds         |
      | SG: SD Performance      |
      | 36 Holes Days           |

  Scenario: Verify Analytics dashboard preview
    Then the dashboard preview should be clear and readable
    And the preview should show actual data visualization
    And the preview should be responsive to screen size
    And the preview should have a proper aspect ratio

  Scenario: Verify expandable sections functionality
    When I click on each analytics section
    Then the section should expand to show detailed information
    And the expansion should be smooth and animated
    And the content should be properly formatted
    And clicking again should collapse the section

  # Standard Package Details Section
  # Description: Detailed view of Standard package management interface
  # - Interface preview screenshot
  # - Feature list with expandable details
  # - Management capabilities overview

  # Standard Package Details Section
  # Description: Detailed view of Standard package management interface
  # - Interface preview screenshot showing roster and schedule management
  # - Expandable management features with detailed explanations
  # - Live scoring interface demonstration
  # - Permission controls and support staff management
  # - Season summary and statistics tracking tools
  # - Practice and qualifying round management
  # - Scoreboard link integration examples

  Scenario: Verify Standard Package management interface
    When I view the "Standard Package: Live Scoring for Qualifying & Practice" section
    Then I should see the management interface preview
    And the interface preview should be clear and readable
    And I should see the following management capabilities:
      | capability                               |
      | Roster management with add/remove        |
      | Schedule creation and editing            |
      | Staff permission controls                |
      | Live scoring interface                   |
      | Stats tracking tools                     |

  # FAQ Section
  # Description: Expandable questions and answers section
  # - Common user questions
  # - Package comparisons
  # - Pricing and upgrade information

  Scenario: Verify FAQ section functionality
    When I click on each FAQ question
    Then the answer should expand smoothly
    And the answer text should be properly formatted
    And only one answer should be expanded at a time
    And clicking again should collapse the answer


  # Entry Section
  # Description: Section between FAQ and Bottom section
  # - Pricing cards repeated for easy access
  # - "Pro or Standard not for you?" message
  # - Continue with Entry option
  # - Free Coach Portal access information

  Scenario: Verify entry section layout
    Then I should see both pricing cards displayed again
    And I should see the "Pro or Standard not for you?" heading
    And I should see information about the free Coach Portal access
    And I should see the "Continue with Entry" button prominently displayed

  Scenario: Verify entry section pricing cards
    Then the pricing cards should maintain consistent styling with top section
    And the cards should show the same prices and features
    And the "Choose" buttons should maintain their respective styles
    And the cards should be properly spaced within the section

  Scenario: Verify entry option details
    Then I should see clear explanation of the Entry level features
    And I should see information about minimum requirements for team sign-up
    And the "Continue with Entry" button should be properly styled
    And the free access information should be prominently displayed

  # Bottom Section
  # Description: Final call-to-action area
  # - Package cards repeated
  # - Support team access
  # - Entry option information

  Scenario: Verify support team section
    Then I should see the support team avatars clearly displayed
    And the avatars should be properly sized and aligned
    And the "Talk to Team" button should be prominently displayed
    And the support section should have proper spacing

  Scenario: Verify entry option information
    Then I should see clear information about the free Coach Portal access
    And the "Continue with Entry" link should be visible
    And the entry option should be properly separated from pricing cards
    And the text should explain the entry level access clearly
