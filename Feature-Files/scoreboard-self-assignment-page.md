# self assignment page 

Feature: User Assignment and Admin Status

As a user of the internal tool, I want to manage my team assignments and view my admin status, so I can collaborate with the correct teams and understand my permissions.

Scenario: Initial state of the User Assignment page (no current team)
    Given I am a regular user
    And I am not a member of any team
    And There are teams available to join, such as "Mount St. Mary's University (Men)" with 8 members
    When I navigate to the "User Assignment (Internal Tool)" page
    Then I should see the heading "User Assignment (Internal Tool)"
    And I should see the section "Admin Status"
    And The text "Current status: Regular User" should be displayed
    And The button "Make Admin" should be visible
    And I should see the section "Team Assignment"
    And The "Current Team Memberships" section should not be visible
    And Under "Join Available Teams," I should see a list of available teams
    And For each team in the list, a "Join" button should be visible
    And I should see the section "Create Organization from School"
    And I should see an input field with the placeholder "School ID..."
    And I should see a button "Create & Join"

Scenario: User successfully joins an available team
    Given I am on the "User Assignment (Internal Tool)" page
    And I am not a member of "Stanford University (Men)" which has 0 members
    When I click the "Join" button next to "Stanford University (Men)"
    Then The "Join" button should change to "Member" and "Leave"
    And "Stanford University (Men)" should move from the "Join Available Teams" list to the "Current Team Memberships" section
    And The membership count for "Stanford University (Men)" should be updated to "(1 members)"

Scenario: User successfully leaves a team
    Given I am on the "User Assignment (Internal Tool)" page
    And I am a member of "Mount St. Mary's University (Men)" which has 8 members
    When I click the "Leave" button next to "Mount St. Mary's University (Men)"
    Then "Mount St. Mary's University (Men)" should be removed from the "Current Team Memberships" section
    And "Mount St. Mary's University (Men)" should be added to the "Join Available Teams" section
    And The membership count for "Mount St. Mary's University (Men)" should be updated to "(7 members)"
    And The "Join" button should be visible next to "Mount St. Mary's University (Men)"

Scenario: User becomes an Admin
    Given I am on the "User Assignment (Internal Tool)" page
    And My "Current status" is "Regular User"
    When I click the "Make Admin" button
    Then The text "Current status: Regular User" should change to "Current status: Admin"

Scenario: User creates a new organization from a valid school ID
    Given I am on the "User Assignment (Internal Tool)" page
    And I have a valid school ID
    When I enter a valid school ID into the "School ID..." input field
    And I click the "Create & Join" button
    Then A new organization should be created
    And I should be assigned as a member to the new organization
    And The new organization should appear under "Current Team Memberships"
    And The "Leave" button should be visible next to the new organization