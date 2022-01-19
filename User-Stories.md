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
2. As a user, I want to be able to create a new listing.
   * There will be a button to create a new listing.
   * The new listing creation page will be a form.
   * If submitted successfully, the new listing will appear on the `/listings` page.
   * If there are errors in the form, the user will be notified about which fields need to be corrected.
3. As a user, I want a page that easily shows what listings there are.
   * Users can click on listings to go to `/listing/:listingId` to see the specific listing.
   * Users may reserve it for a time, adding it to their 'bookings'.
4. As an owner, I want to be able to edit and delete my listing.
   * In each listing, if the user viewing it is the owner, they will have access to an edit button.
   * Inside the edit modal, they may edit the price, details, and the name of the listing, but not the location.
   * Inside the edit modal, they may delete the listing, which will remove it from `/listings`.

## Reviews

1. As a user, I want to be able to leave reviews for listings.
   * Under each listing there will be a section for reviews.
   * Users may create a review with a rating out of 5 about the listing they are on.
   * Users may edit / delete their reviews.

## Bonus Feature User Stories

... coming soon