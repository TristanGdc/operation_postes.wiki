# Operation_postes routes

**A router is used to distribute the user actions to the proper controller.**

### ControllerMain routes :
- `home` : Display homepage.  
Note : this is also the default route used for any unrecognized route.
 


### ControllerUser routes :
- `registerForm` : Form for the user to register. An 'error' argument can be used :
  - "wrong-password-retype" : The two passwords don't match.
  - "existing-email" : The email address provided is already in use.
  - "empty-field" : The form hasn't been entirely filled.
  - "email-format" : The email address provided doesn't have a valid format.
  - "long-email" : The email address is too long (>50 char).

- `register` : Handle the register form content.

- `registered` : Display a page to confirm user's registration

- `loginForm` : Form for the user to register. An 'error' argument can be used :
  - "wrong-password" : The provided password isn't the same as the one in the database.
  - "unknown-email" : The email address provided isn't known from the database.
  - "empty-field" : The form hasn't been entirely filled.

- `login` : Handle the login form content.

- `logout` : Log the user out (destroy the session global variable).
