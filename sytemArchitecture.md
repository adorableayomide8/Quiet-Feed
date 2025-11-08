‘QUIET FEED’ Guide 

USER INTERACTION:

When a user opens the ‘Quiet Feed’ app and uploads a post, the frontend collects the data such as the video file and privacy setting. This data is sent to the backend API through HTTPS requests. 


PROCESSING REQUESTS (BACKEND - DATABASE & STORAGE):

The backend receives the request, validates it and checks for user authentication via JWT.

The backend stores basic post information like the poster;s username, caption, timestamp and media URL in MongoDB.

The actual video or photo file is uploaded to Firebase Storage, and the file link is saved in the database. 


FETCHING DATA (BACKEND - FRONTEND):

When a user scrolls their ‘Quiet Feed’ homepage, the frontend requests posts from the backend.

The backend retrieves the needed data from Mongo DB and sends it back. 

The frontend then displays it in a clean, minimal layout for the user. 


AUTENTICATION FLOW:

 WHen a user logs in, the frontend sends credentials to the backend. 

The backend verifies them and generates a JWT token.

The token is securely on the frontend and attached to every new request for authorization. 
