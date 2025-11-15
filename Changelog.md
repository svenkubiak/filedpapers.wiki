All notable changes to this project will be documented in this file.

## Version 4.0.2  - 15.11.2025

#### Other
- Version bumps
- UI improvements

## Version 4.0.1  - 04.11.2025

#### Other
- Optimized preview generation

## Version 4.0.0  - 03.11.2025

#### Added
- Added Dark mode
- Added E-Mail notifications for account changes

#### Other
- Version bumps
- Refactored MFA handling
- Adopted settings handling

## Version 3.3.1  - 05.09.2025

#### Added
- Added CSRF validation

#### Other
- Version bumps

## Version 3.3.0  - 05.08.2025

#### Added
- Added archive function

#### Other
- Version bumps

## Version 3.2.0  - 01.07.2025

#### Added
- Added the option to rename a category

#### Fixed
- Fixed an issue with the startup cleanup queries

#### Other
- Performance improvements on MongoDB queries
- Removed confirmation modal for deleting a bookmark
- Complete JavaScript refactoring
- Better API error management
- General refactorings and improvements
- Sonar refactorings
- Version bumps

## Version 3.1.3  - 27.06.2025

#### Fixed
- Fixed an issue when adding a bookmark to a non-inbox category
- Fixed an issue when an invalid category was passed to dashboard

#### Other
- Performance improvements on mongodb queries

## Version 3.1.2  - 27.06.2025

#### Other
- Minor code cleanup
- Version bumps

## Version 3.1.0  - 27.06.2025

#### Added
- Added additional healthchecks in docker compose 

#### Other
- Minor code cleanup
- Version bumps

## Version 3.0.0  - 03.06.2025

#### Added
- Added new Metscraper docker image for preview image generation

#### Other
- Minor code cleanup
- Version bumps

## Version 2.3.10  - 20.05.2025

#### Other
- Minor code cleanup
- Version bumps

## Version 2.3.9  - 14.05.2025

#### Fixed
- Fixed an issue that prevented Modals from closing

#### Other
- Minor code cleanup
- Version bumps

## Version 2.3.8  - 17.04.2025

#### Other
- Minor code cleanup

## Version 2.3.7  - 16.04.2025

#### Other
- Modals do not auto close any more and wait for the request to finish
- LinkPreview now supports the language of the user
- Added creation of logs folder to install script and set current version to compose.yaml

## Version 2.3.6  - 15.04.2025

#### Fixed
- Fixed multiple issues in LinkPreview generator
- Fixed new file logging configuration

#### Please do not use any version between 2.3.0 and 2.3.6! There was an issue which cause a different behaviour on local development and deployment.

## Version 2.3.0  - 14.04.2025

#### Added
- Added logging to file outside the container
- Added option to resync all items

## Version 2.2.3  - Released 14.04.2025

#### Other
- Improved link preview

## Version 2.2.2  - Released 14.04.2025

#### Added
- Added additional logging if an item could not be added
- Added auto conversion of "older" images if store images was activated later
- Added build-in link preview generator instead of external library

#### Other
- Version bumps
- Modal enter/return now only works on non-destructive actions

## Version 2.2.1  - Released 11.04.2025

#### Added
- Added option to use enter/return key in modals

#### Fixed
- Fixed an issue that messed up the export from new local image storages

## Version 2.2.0  - Released 10.04.2025

#### Added
- Added new optional to store images locally
- Added additional tooltips

#### Fixed
- Fixed error when trying to delete an item in trash

#### Other
- Sonar refactorings
- Version bumps

## Version 2.1.14  - Released 28.03.2025

#### Fixed
- Fixed an issue with polling when category was blank
- Fixed 404 for placeholder images

## Version 2.1.13  - Released 28.03.2025

#### Fixed
- Fix a bug that prevented adding an item via browser extension

#### Other
- Sonar refactorings
- Improvements and refactorings

## Version 2.1.12  - Released 24.03.2025

#### Other
- Switched Docker base images

## Version 2.1.11  - Released 24.03.2025

#### Other
- Improvements and refactorings

## Version 2.1.10  - Released 20.03.2025

#### Added
- Added about page

#### Other
- UI refactorings

## Version 2.1.9  - Released 19.03.2025

#### Fixed
- Fixed build script to set the correct version

## Version 2.1.8  - Released 19.03.2025

#### Added
- Version information in sidebar

## Version 2.1.7  - Released 19.03.2025

#### Fixed
- Fixed issue in new polling feature

## Version 2.1.6  - Released 19.03.2025

#### Added
- Added polling for new items in each category

#### Other
- Sonar refactorings

## Version 2.1.5  - Released 10.03.2025

#### Added
- Added option to logout from all devices

#### Fixed
- Fixed typo in readme
- Fixed typo on Toast when trash was emptied

#### Other
- Sonar refactorings

## Version 2.1.4  - Released 06.03.2025

#### Added
- Added search functionality

#### Other
- Version bumps

## Version 2.1.3  - Released 21.02.2025

#### Fixed
- Fixed an issue that would not load the correct email template

## Version 2.1.1  - Released 21.02.2025

#### Added
- Added missing translations
- Added translations of emails

#### Fixed
- Fixed clipping of tooltip
- Fixed an issue where the language cookie was not set correctly

## Version 2.1.0  - Released 19.02.2025

#### Added
- Added i18n support
- Added translations for German and English
- Added info text in user profile
- Added option to change the user language in user profile

#### Other
- Sonar refactorings
- Minor refactorings and improvments

## Version 2.0.1  - Released 13.02.2025

#### Fixed
- Fixed a typo in the confirmation mail
- Fixed an issue in the API that would require a category when adding an item

#### Other
- Minor improvement to the card layout

## Version 2.0.0  - Released 11.02.2025

#### Added
- Added SMTP configuration
- Added MFA to Web-Application and API
- Added Password reset functionality
- Added confirmation of email address after registration
- Added information email after password change
- Added additional unit tests
- Added change email flow

#### Changed
- URL in web application now truncates after 30 characters

#### Other
- Various refactorings and improvements
- Version bumps

## Version 1.0.2  - Released 18.01.2025

#### Added
- Added ETag handling for retrieving bookmarks from a category

## Version 1.0.1 - Released 15.01.2025

#### Added
- Added cyclonedx for SBOM generation
- Added jacoco plugin for code coverage analysis
- Added option to delete account
- Added 'restart: always' to compose.yaml
- Added more unit tests

#### Changed
- Moved all "can not be null" to a dedicated class

#### Other
- Various refactorings and improvements

## Version 1.0.0 - Released 13.01.2025

#### Added
- Initial release
