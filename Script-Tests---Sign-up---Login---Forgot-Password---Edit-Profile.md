# Sign-up

### 1. You should not be able to register with any info missing.

### 2. If you try to register an already recorded e-mail on our records:
* If its status is "Pending", the signup workflow should work;
* If its status is "Active", you should be asked if you want to recover your password.

### 3. When Signing-up, we will ask you to confirm your e-mail.
* When signing-up, you should be prompt a success message.
* When confirming your e-mail, you should be prompt a success message.

# Login

### 1. If you try to login without having your e-mail confirmed, you should be prompt an error asking you to validade your e-mail.
* You should be able to ask our platform to resend the confirmation code.
* Asking to resend the confirmation code, you should be prompt a success message.

# Forgot Password

### 1. If you try to reset a password from an e-mail that doesn't exist, you will be prompt an error message.

### 2. Asking to reset your password will lock the account. 
* Successfully asking to reset the password should prompt a success message.
* An e-mail should be sent.
* Clicking the e-mail link, you should be sent to a page to register a new password.
* The password should be challenged. If they are not equal, you will be prompt an error message.
* You should be able to register your old password as new password.
* You should be able to login without confirming you e-mail.

# Edit Profile

### 1. Changing "full name" should correct the name
* The name should not be less than a character, otherwise it should prompt an error message.
* If the fields are empty, you should be prompt an error message.

# Edit Profile / Change Password

* User can't change his password for the same current password, an error message should prompt if he tries to.
* The password should be challenged. If they are not equal, you will be prompt an error message.
* All fields should be filled, otherwise an error message should prompt.
* The account will be locked until the user confirms the new e-mail.