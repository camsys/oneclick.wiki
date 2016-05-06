# General API Notes
## Format of URL
<base_url>/api/v1/<object>/<method>

## Authentication
Authentication
In order to make trip requests, save personal POIs and other actions that require a user to be logged in a X-User-Email and X-User-Token must be passed along with the request as a header. 
Example: 
    --header "X-User-Email: dedwards@camsys.com" --header "X-User-Token: vEUuxxx5zH9Z1wgZQ7PU"
If these headers are not provided, then it is assumed that a guest users is making the request and appropriate privliges will be enforced.




