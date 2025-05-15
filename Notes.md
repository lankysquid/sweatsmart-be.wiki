5/7
features? 
* Add password to database so user doesn't have to re-authorize strava
* show first last strava workout type when page loads

5/1
Stefan - local database connected?

4/23
FIRST FIX ERROR - failed: FATAL:  role "default" does not exist - something to do with POSTGRES 
Get local dev database working (right now dev is creating user in production database) + get vercel database linked up with production database


4/2
double check vibe code in models.py (class meta and user manager code) double check athlete object attributes line up with views.py and models.py. 
RUN MIGRATIONS
create a user! 
Create local database for development  (get prod working first, then dev, or dev first if that makes sense)

3/19
add /athletes api get request to strava and grab user_id and user name, make a "create user" function (in strava_auth?) that grabs the data and adds to database