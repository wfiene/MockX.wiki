# Demo User
As a visitor to MockX it would be beneficial to have a button tied to the login form that would allow me to sign in as a demo user to browse the site without having to create a new account.

# Sign Up:
As am unregistered user I would like to be able to create a new account for the website via a sign up form.

Route "/signup"
- The sign up form should ask me for my first and last name along with my email and password
- The form should display proper validation errors when input data is not formatted correctly
- Proper completion of a form should redirect me to a home page

![sign-up](https://user-images.githubusercontent.com/104230573/214367772-54622efe-20bf-46ca-80f8-049ac7b13678.png)


# Login
As a user with an existing account I would like to be able to login via a login form.

Route "/login"
- The login form should ask me for my email and password
- Upon successful competition I should be redirected to the home page
- Otherwise I should be shown validators that match the errors

![log-in](https://user-images.githubusercontent.com/104230573/214369479-3facbb5e-b0ca-4227-9239-f6560b9013ff.png)


# Items
As a logged in user, I would like to be able to add an item for sale with all of its details and an image.

Routes "/items" "/items/:id" "/items/:id/delete"
- An item should have a name, category, color, image and price
- When an item is clicked on ("/items/:id") it should display all of its details plus reviews/comments
- When an item is deleted all of the reviews/comments should be deleted along with it
- An item should be able to be edited in all of its categories
- An item should be able to be deleted.

![item](https://user-images.githubusercontent.com/104230573/214373974-b6cdaf79-af98-4252-bcd7-b39ce13fe313.png)


# Reviews
As a logged in user I would like to be able to add reviews to items so long as I am not the one who listed the item

Route "/items/:id/reviews"
- A created review should have a star rating, comment, and the name of the user who created the review
- A user should be able to leave a rating on a review without leaving a comment
- A review should be able to be edited and deleted by the user who created the review

![reviews](https://user-images.githubusercontent.com/104230573/214375145-75d775cb-51d7-40c9-a60a-2b65ac727470.png)

 