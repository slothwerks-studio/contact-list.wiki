## Version 0.1.0
__Release date: March 13, 2021__

Initial release.

- Contact name and phone number may be added using form
- Contacts are listed in a contact list area as anchor tags
- Pressing the tag on a mobile device allows user to call the contact

## Version 0.2.0
__Release date: April 12, 2021__

Implemented CRUD feature.

- Added update and remove buttons to contacts in contact list
- Added form modes ("Add" vs. "Update")
- Contact objects now have unique identifiers
- Added cancel button for form in Update mode
- UI tweaks and improvements

## Version 0.2.1
__Release date: April 18, 2021__

- Fixed issues with cancel button for Update Contact form
- UI tweaks and improvements

## Version 0.3.0
__Release date: April 23, 2021__

Implemented localStorage feature.

- Contacts and newContactId now stored in localStorage
- Script checks for existing data upon load
- localStorage data updated when changes are made to contacts

## Version 0.3.1
__Release date: April 23, 2021__

- Added UUID generator function
- newContactId integers now replaced with UUID strings

## Version 0.3.2
__Release date: April 29, 2021__

- Form inputs now have max character constraints

## Version 0.3.3
__Release date: April 30, 2021__

- Phone number now must follow RegEx pattern (exactly 10 digits, ie 0-9)
- Added `favicon.ico` to repo