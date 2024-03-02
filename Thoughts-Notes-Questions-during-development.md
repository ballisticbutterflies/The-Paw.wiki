03/02/2024
Front end interactivity features? 

Do we want a formal home page or do we want do just have all businesses appear on the home page - formal home page with category cards

Categories: Vets(exotic, emergency, equine, large animal, General clinic, specialty clinics), Restaurants(), Parks(dog parks, hiking, trails), Grooming, Shopping (like lowes allows dogs), Boarding, Pet-Friendly hotels/stays. Services (pet sitters in home, walking, photog), Training services

Google maps API Notes: 
Use google maps geocoding api on business creation to get longitude and latitude.
When populating map and map location on website, pull longitude and latitude from db, and if null, then do not add to map

Add reviewId to images table so that we have a cascading effect when a review is deleted.