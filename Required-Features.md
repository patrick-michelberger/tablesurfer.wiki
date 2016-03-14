| Feature | Client  | Server  |
|---------|---------|---------|
| `createAccount(email, password, firstName, lastName)`  | Yes (app/account/signup)  | Yes (POST user/) |      
| `deleteAccount(password)`                              | No (Only for admins) (app/admin) | No (Only for admins) |
| `login(email, password)`                               | Yes (app/account/login)   | Yes | 
| `addPhone(phoneNumber)`                                | Yes (app/tsPhone)  |   |      
| `verifyPhone(verifyCode)`                              | Yes (app/tsPhone)  |   |
| `addCampusMail(campusMail)`                            | No  |   | 
| `verifyCampusMail(verifyCode)`                         | No  |   | 
| `changeEmail(newEmail)`                         | No  | Partially (missing: sending verify code by email) | 
| `changePassword(oldPassword, newPassword)`                         |  Yes (app/account/settings) | Yes | 
| `forgotPassword(email)`                         |   |   | 
| `resetPassword(verifyCode)`                         |   |   | 
| `changeCity(newCity)`                         | Yes (app/tsCity)  | Yes | 
| `changePhone(newPhoneNumber)`                         | Yes(app/tsPhone)  | Yes | 
| `getDates(city)`                         | No  | No | 
| `getTables()`                         | No  | No | 
| `attendDate(dateId)`                         | No  | No | 
| `unattendDate(dateId)`                         | No  | No | 
| `leaveTable(tableId)`                         | No  | No | 
| `inviteFriend(dateId, user)`                         | No  | No | 
| `acceptInvite(dateId)`                         | No  | No | 
| `declineInvite(dateId)`                         | No  | No | 
