Now the project has user login, user register and user profile page, and a page to create a new post. All the domain objects (user, post) are linked with the database either using mongodb and mongoose. All the links to the user's webpages are declared in `config.js`:

* `#/user/login` to login
* `#/register` to register
* `#/user/:userId` to go to user's profile

Next step:
- Maintain user in passportJS
- Allow user to create a post
- Upload images in user's post
- View all user's post
- Using Facebook API to share user's post.