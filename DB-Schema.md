![DB Schema](https://github.com/enochtan17/finalProject-lotrBnb/blob/main/dbSchema.png)

    Table users {
      id int [pk, increment] // auto-increment
      name varchar
      email varchar
      password varchar
      bio varchar
    }
    
    Table listings {
      id int [pk, increment]
      owner_id int
      name varchar
      description varchar
      address1 varchar
      address2 varchar
      city varchar
      state varchar
      country varchar
      zipcode int
      latitude float
      longitude float
      image_url varchar
      price int
    }
    
    Ref: listings.owner_id > users.id
    
    Table bookings {
      id int [pk, increment]
      listing_id int
      user_id int
      start_date datetime
      end_date datetime
      num_guests int   
    }
    
    Ref: users.id < bookings.user_id
    Ref: listings.id < bookings.listing_id
    
    Table reviews {
      id int [pk, increment]
      guest_id int
      listing_id int
      rating int
      comment text
    }
    
    Ref: users.id < reviews.guest_id
    Ref: listings.id < reviews.listing_id