
**Date:** 2025-04-13  
**Environment:** Docker (Test Deployment)  

---

## Objective

Smoke testing performed to verify that the core functionality of RecipeBook is working after the latest build. This includes authentication, recipe creation, basic viewing, and system responsiveness.

---

## 🧪 Smoke Test Checklist

| #  | Area                     | Test Case                                     | Result | Notes                         |
|----|--------------------------|-----------------------------------------------|--------|-------------------------------|
| 1  | Authentication           | User can sign up and receive email            | ✅     | -                             |
| 2  | Authentication           | Login with valid credentials                  | ✅     | -                             |
| 3  | Authentication           | Access authenticated page                     | ✅     | -                             |
| 4  | Recipe Management        | Create a recipe with required fields          | ✅     | -                             |
| 5  | Recipe Management        | View own recipe                               | ✅     | -                             |
| 6  | Recipe Management        | Delete own recipe                             | ✅     | -                             |
| 7  | Search & Sorting         | Search by title                               | ❌     | Search not implemented        |
| 8  | Search & Sorting         | Sort by comments number                       | ✅     | -                             |
| 9  | Comments & Likes         | Leave comment on recipe                       | ✅     | -                             |
| 10 | Comments & Likes         | Like/unlike recipe                            | ✅     | -                             |
| 11 | User Profile             | View profile                                  | ✅     | -                             |
| 12 | Error Handling           | 404 page                                      | ❌     | Displays system error         |
| 13 | Performance              | Load home page with many recipes              | ⚠️     | Loads slowly                  |
| 14 | Security                 | Brute force login protection                  | ❌     | No rate limiting              |
| 15 | Session                  | Logout and session expiration                 | ✅     | -                             |

---

## 🚦 Smoke Test Result

- **Passed**: 11  
- **Failed**: 3  
- **Warnings**: 1  

**Status:** 🔴 *Build has issues and should not be promoted to production yet.*

---

## Defects to Address

- Implement search functionality (title, ingredient, tags)
- Replace system error on 404 with user-friendly page
- Add login rate limiting to prevent brute-force attacks
- Improve performance on pages with many recipes

