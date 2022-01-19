## User Auth

1. As an existing user, I want to be able to log in.
   * A login button directs a user to the login page.
   * The user enters his/her credentials, namely email and password.
   * If validated, the user will log in and be redirected to the splash page.
   * If invalid, error handling will show up saying invalid credentials.
2. As a new user, I want to be able to sign up.
   * A signup button directs a user to the signup page. 
   * The user fills out a form with their name, email, and password.
   * If validated, the user will be logged in and redirected to the splash page.
   * If any form field is invalid, error handling will show up indicating which error needs to be fixed.
3. As a guest user, I want to be able to peruse the website with a demo login.
   * On the login page, a user can click a demo login button to see the site without registering.
   * The demo user can perform any action under the demo account.

## Splash Page

1. As a user, I want a splash page that is aesthetically pleasing and lets me know what the site is about.
   * The frontend route `/` is shown and has intuitive links to start browsing and booking listings.

## Listings Page

1. As an owner, I want a page that shows off my listing in an informative and intuitive way.
   * The `/listings` page will show a scrollable list of properties with images.
   * There will be a button to create a new listing.
   * Users can click on listings to go to `/listing/:listingId` to see the specific listing.