# Welcome to the behat-seWINium wiki!

The aim is to provide a Behat extension for the purposes of running Windows GUI Test.

#Sample Syntax

   Feature: Testing behat package

   @all
   Scenario: Basic - Have access to Behat+seWINium
        Given I am using seWINium
        Given I have a seWINium key
        Given I can contact seWINium
        Given I can find a window titled "Untitled - Notepad