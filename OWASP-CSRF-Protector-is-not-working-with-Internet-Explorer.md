
CSRF Protector is working with Firefox, Chrome but it is not working
with Internet Explorer (IE). I tested with IE8, IE10, IE11.

I observed that csrf_token posted ($_POST) by browser is correct. But
csrf_token of session stored on previous request has been changed
automatically (without changing by refresh etc.). and that is why tokens
have been mismatched.

I observed that time gap between two contiguous requests also matter.
This token mis-matching comes earlier if time gap is lesser. What is
solution? Please Help Me!