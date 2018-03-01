# Escenarios de pruebas de aceptación

## UHabit

```gherkin
Feature: Create new habit
    AS an user I WANT to create a new habit FOR track my progress in different activities.

Scenario: The user can create new a habit

    Given The user is in the home of the app
    When He press the create a new habit button
    And fill the form with <name> and <question>
    Then the user can see the new habit in the app

    Examples:
        |name     |question                                   |
        |read     |Did you read in the morning?               |
        |breakfast|Did you take your breakfast in the morning?|
```

## K9 Mail

```gherkin
Feature: Send a mail
    AS an user I WANT to send an email FOR deliver personal information.

Scenario: The user can send an email through the app

    Given The user has an account already configured in the app
    When 
    And fill the form with <name> and <question>
    Then the user can see the new habit in the app

    Examples:
        |name     |question                                   |
        |read     |Did you read in the morning?               |
        |breakfast|Did you take your breakfast in the morning?|
```

## K9 Mail

```gherkin
Feature: Send a mail
    AS an user I WANT to send an email FOR deliver personal information.

Scenario: The user can send an email through the app

    Given The user has an account already configured in the app
    And the user is in the inbox
    When 
    And fill the form with <name> and <question>
    Then the user can see the new habit in the app

    Examples:
        |name     |question                                   |
        |read     |Did you read in the morning?               |
        |breakfast|Did you take your breakfast in the morning?|
```