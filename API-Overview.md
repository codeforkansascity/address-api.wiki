# Wrapped Responses
We always return 

* code – contains the HTTP response status code as an integer.
* status – contains the text: “success”, “fail”, or “error”. Where “fail” is for HTTP status
response values from 500-599, “error” is for statuses 400-499, and “success” is for everything
else (e.g. 1XX, 2XX and 3XX responses).
* message – only used for “fail” and “error” statuses to contain the error message. For
internationalization (i18n) purposes, this could contain a message number or code, either alone
or contained within delimiters.
* data – that contains the response body. In the case of “error” or “fail” statuses, this contains the
cause, or exception name.

# Errors
We uses conventional HTTP response codes to indicate success or failure of an API request. In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that resulted from the provided information (e.g. a required parameter was missing, a charge failed, etc.), and codes in the 5xx range indicate an error with our server.


Not all errors map cleanly onto HTTP response codes, however. When a request is valid but does not complete successfully (e.g. a invalid state code, or KIVA id not found), we return a 402 error code.

* If a search does not return an address we will issue a 402 with no data.


Sources:
* http://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/
* https://github.com/tfredrich/RestApiTutorial.com/raw/master/media/RESTful%20Best%20Practices-v1_2.pdf
