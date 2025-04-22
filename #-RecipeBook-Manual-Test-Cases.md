# RecipeBook Manual Test Cases
## Authentication & Authorization
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 1  | Sign up with valid credentials | User is registered and email is sent | - |
| 2  | Sign up with existing username | Error message shown | No error message, yet user is not created |
| 3  | Sign up with invalid email format | Validation error shown | - |
| 4  | Sign up with empty required fields | Validation errors shown | - |
| 5  | Sign up with weak password | Warning or rejection | Weak passwords is not allowed, but no message is shown |
| 6  | Sign up with mismatching confirm password | Error shown | - |
| 7  | Login with valid credentials | User is logged in | - |
| 8  | Login with wrong password | Error shown | - |
| 9  | Login with unregistered username | Error shown | - |
| 10 | Logout | Session ends | - |
| 11 | Access authenticated page while logged out | Redirect to login | - |
| 12 | Reset password flow | Email sent and link works | - |
| 13 | Register/login with special characters in username | Works as expected | - |
| 14 | Login rate limiting | Login blocked after too many attempts | No rate limiting |
| 15 | Session timeout after inactivity | Session expires | - |
---
## Recipe Management
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 16 | Create recipe with all required fields | Recipe saved | - |
| 17 | Create recipe without title | Error shown | - |
| 18 | Create recipe with long description | Saved correctly | - |
| 19 | Edit own recipe | Update successful | Editing is not implemented yet |
| 20 | Delete own recipe | Deleted | - |
| 21 | Delete someone else's recipe | Access denied | - |
| 22 | View full recipe | Displays all details | - |
| 23 | Many ingredients | All saved | - |
---
## Search & Sorting
| #  | Test Case | Expected Result | Defect found|
|----|-----------|------------------|------------------|
| 24 | Search by title | Matches found | Search not implemented |
| 25 | Search by ingredient | Matches found | Search not implemented |
| 26 | Search by tag | Matches shown | Search not implemented |
| 27 | Sort by Likes count | Works | - |
| 28 | Sort by Comments count | Works | - |
| 29 | Sort by Time needed | Works | - |
| 30 | Non-existent search | "No results" shown | - |
---
## User Profile
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 31 | View own profile | Info shown | - |
| 32 | Edit profile | Changes saved | Not implemented |
| 33 | Change password | Email sent and link works | - |
| 34 | View another user profile | Public info only | - |
| 35 | View user’s recipes | Recipes listed | - |
| 36 | View user’s recipes sorted | Works | - |
| 37 | View own recipes | Recipes listed | - |
| 38 | View own recipes sorted | Works | - |
---
## Comments & Likes
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 39 | Leave comment | Comment saved | - |
| 40 | Delete own comment | Removed | - |
| 41 | Edit comment | Updated | Not implemented yet |
| 42 | Delete others comments | Blocked | - |
| 43 | Add like | Like saved | - |
| 44 | Like own recipe | No like saved | - |
| 45 | Press 'Like' button second time for same recipe | Like deleted | - |
| 46 | View favorites | List shown | - |
| 47 | Sort favorites by Likes count | Works | - |
| 48 | Sort favorites by Comments count | Works | - |
| 49 | Sort favorites by Time needed to cook | Works | - |
| 50 | View favorites while logged out | Blocked | - |
---
## Accessibility & UI
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 51 | Color contrast | Legible | - |
| 52 | Tab order | Logical flow | - |
| 53 | Labels for inputs | All labeled | - |
| 54 | Focus on error messages | Messages easy to notice | - |
| 55 | Button sizes on mobile | Clickable | - |
| 56 | Alt text on images | All have it | - |
| 58 | Page title updates | Accurate titles | - |
| 59 | Focus on success messages | Messages easy to notice | - |
---
## Email Notifications
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 60  | Registration confirmation email | Email received | - |
| 61  | Password reset email | Contains reset link | - |
| 62  | Password recovery email | Contains reset link | - |
| 63  | Email format | Clear and well-formatted | - |
| 64  | Spam folder test | Not flagged | - |
| 65  | Success message about sent email | Message shown | - |
---
## Error Handling & Validation
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 66  | Submit empty form | Error messages | - |
| 67  | Server down | Graceful error | App crashes |
| 68  | 404 page test | Friendly page | Just system error |
| 69 | Internal error simulation | User-friendly error | Stack trace shown |
| 70 | Form error focus | Scroll to error | User unsure what failed |
| 71 | Long input strings | Truncated or wrapped | - |
---
## Mobile Responsiveness
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 72 | Open on phone browser | Layout adjusts | - |
| 73 | Tap buttons | Works with finger, not too small | - |
| 74 | View recipes lists | Scrollable or grid, no images overflow | - |
| 75 | Use sorting filters | Mobile-friendly UI | - |
| 76 | Login form on mobile | Fits screen | - |
| 77 | View recipes details | Scrollable or grid, no images overflow | - |
---
## Data Validation (Forms)
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 78 | Recipe title required | Error if empty | - |
| 79 | Tag character limit | Enforced | - |
| 80 | Special characters in fields | Escaped and allowed | - |
| 81 | Numeric fields | Non-numeric rejected | - |
| 82 | Email fields | Non-email rejected | - |
| 83 | Email required while sign up | Error if empty | - |
| 84 | Error messages for validation | Clear and understandable | No error messages for some cases |
| 85 | Required fields marked | Asterisk present | Not implemented on UI, unclear to user |
---
## Security
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 86 | Strong password | Only 8+ symbols with at least one number, uppercase and lowercase letter and other symbol allowed | - |
| 87 | Accessing other user’s private data | Access denied | - |
| 88 | Accessing pages where authentification is needed without login | Access denied | - |
| 89 | Redirect to login where authentification is needed | Works | - |
| 90 | Login tries limiting | Blocked after many tries | Brute force possible, as no limit set |
| 91 | HTTPS enforced | Redirected to HTTPS | Plain HTTP allowed (dev mode, so not really a problem yet)|
| 92 | Password stored securely | Hashed only | - |
| 93 | Session ends after timeout | Works | - |
---
## Performance & Load
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 94 | Load page with many recipes | Loads fast | A bit slow load |
| 95 | Scroll through page | Smooth | - |
| 96 | API response time | Under 2s | - |
| 97 | Recipe with 100+ ingredients | Displayed correctly | - |
| 98 | Profile with many likes | Loads efficiently | - |
| 99 | Recipe with many comments | Loads efficiently | - |
---
## Logging
| #  | Test Case | Expected Result | Defect found |
|----|-----------|------------------|------------------|
| 100 | Logging available | Yes | - |
| 101 | Seq logging UI available | Yes | - |
| 102 | Logs for HTTP methods | Logging works| - |
| 103 | Other logs | All actions logged | - |
| 104 | Logs for errors | Error messages shown with all details | - |
---
## Defects Summary
| #   | Test Case | Expected Result | Actual result                                                                 | Priority |
|------|--------------------------------|----------------------------|-----------------------------------------------------------------------|----------|
| 2    | Sign up with existing username | Error message shown | No error message shown when signing up with an existing username           | Medium   |
| 5    | Sign up with weak password | Warning or rejection | Weak passwords rejected without user message                               | Medium   |
| 14   | Login rate limiting | Login blocked after too many attempts | No rate limiting on login attempts (brute-force protection missing)   | High     |
| 19   | Edit own recipe | Update successful | Recipe editing not implemented                                             | Medium   |
| 24–26| Search by title/tag | Matches found | Search functionality not implemented                                       | High     |
| 32   | Edit profile | Changes saved | User profile editing not implemented                                       | Medium   |
| 41   | Edit comment | Updated comment | Comment editing not implemented                                            | Low      |
| 67   | Server down | Graceful error | App crashes when the server is down                                        | High     |
| 68   | 404 page test | Friendly page | 404 error shows system error instead of friendly page                      | Medium   |
| 69   | Internal error simulation | User-friendly error page | Stack traces exposed on internal errors                                    | High     |
| 70   | Form error focus | Scroll to error | Error messages don't guide users to failed fields                          | Low   |
| 84   | Error messages for validation | Clear and understandable messages | Some form validation errors don’t display messages    | Medium   |
| 85   | Required fields marked | Asterisk present | Required fields not visually marked                                        | Low      |
| 90   | Login tries limiting | Blocked after many tries | Brute-force login possible due to no limiting                              | High     |
| 91   | HTTPS enforced | Redirected to HTTPS | No HTTPS provided (dev mode acceptable)                                 | Low      |
| 94   | Load page with many recipes | Loads fast | Page with many recipes loads slowly                                        | Medium   |