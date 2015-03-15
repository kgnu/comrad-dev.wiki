Introduction

The web services are intended to provide an API to interact with the playlist system. They should be able to be used both internally and externally.
Response HTTP Status Codes

    401: The client is not authenticated. Currently the only way to authenticate is through the login form of the Playlist application.
    403: The client is authenticated but does not have adequate privileges to execute the request.
    404: The requested web service does not exist.
    408: The client was authenticated, but the session has expired. 