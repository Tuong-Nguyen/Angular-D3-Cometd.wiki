# Types
## Session storage
### When use?
> Designed for scenarios where the user is carrying out a **single transaction** or **multiple transactions** in **different windows** at the same time.

### Example
A user could be buying plane tickets in two different windows using the same site. If using cookies, this could potentially causing the user to buy two tickets for the same flight without really noticing.

* In html, a page could have a checkbox that user ticks to indicate that they want insurance
```html
<label>
 <input type="checkbox" onchange="sessionStorage.insurance = checked ? 'true' : ''">
  I want insurance on this trip.
</label>
```
* In script, check whether user had checked the checkbox or not
```javascript
if (sessionStorage.insurance) { ... }
```
### Delete webstorage
The Session Storage Data would be deleted by the browsers immediately after the session gets terminated.

## Local storage (DOM storage)
### When use?
> Designed for **smaller** amounts of data, storing **simple** session data, for example, a user's name, some request to actual database