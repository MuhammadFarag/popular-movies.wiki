# Testing Internet Connectivity success with a remote server

### A code snippet for checking for proper connectivity with a remote server
    public void testURL() throws Exception {
        String strUrl = "http://stackoverflow.com/about";

        try {
            URL url = new URL(strUrl);
            HttpURLConnection urlConn = (HttpURLConnection) url.openConnection();
            urlConn.connect();

            assertEquals(HttpURLConnection.HTTP_OK, urlConn.getResponseCode());
        } catch (IOException e) {
            System.err.println("Error creating HTTP connection");
            e.printStackTrace();
            throw e;
        }
    }

source: http://stackoverflow.com/questions/285860/how-can-i-programmatically-test-an-http-connection

### IOException when server returns HTTP UNAUTHORIZED
When attempting the previous code snippet the following exception was thrown: java.io.IOException : No authentication challenges found. This is due to the requirement of "WWW-Authenticate" header in the response that is not found.

When testing was made for themoviedb.org server, which returns HTTP UNAUTHORIZED when no key is provided in the url, the following code was used

    public void testRetrievingMoviesDataFromServerWithoutKeyWillResultInUnauthorizedResponse() throws Exception {
        String url = "http://api.themoviedb.org/3/discover/movie?sort_by=popularity.desc";
        HttpURLConnection httpURLConnection = (HttpURLConnection) new URL(url).openConnection();
        httpURLConnection.connect();
        int responseCode;
        try {
            responseCode = httpURLConnection.getResponseCode();
        } catch (IOException e) {
            responseCode = httpURLConnection.getResponseCode();
        }
        assertEquals(HttpURLConnection.HTTP_UNAUTHORIZED, responseCode);
    }

source: http://stackoverflow.com/questions/12931791/java-io-ioexception-received-authentication-challenge-is-null-in-ics-4-0-3