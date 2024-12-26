# Getting Started

The API can be used with any programming language not just JS

POST /api/report
----------------

Endpoint to submit a report. Requires authentication via a Bearer token.

### Headers

*   **Authorization**: `Bearer <token>` (required)
*   **User-Agent**: Automatically included by the client. Adds the user-agent to the report unless already provided in `additional`.

### Request Body

    {
      "error": {
        "message": "Error Message",
        "stack": "Error stack",
      },
      "additional": {
        "key": "value", // Any additional information in JSON format
        "example": "data"  
      }
    }

### Response

The response returns the unique report ID if successfully created:

    {
      "reportID": "uniqueReportID"
    }

### Example Curl Request

    curl -X POST https://example.com/api/report \
       -H "Authorization: Bearer your_token" \
       -H "Content-Type: application/json" \
       -d '{
         "error": "An unexpected error occurred.",
         "additional": {
           "details": "More information about the error."
         }
       }'

## Authorization

You can find your authorization token [here](https://airer.vercel.app/portal/integrate.html)