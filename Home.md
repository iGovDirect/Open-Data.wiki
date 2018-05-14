# Standardized-Open-Data

On February 2st, 2017, the 5 largest counties/regions (of 20) receives a request to open-data in accordance with the act 2010:566 on the re-use of the following public administration documents:


1. Coming motions
  
2. Decision support documents
  
3. Results of votes

As the data is required in the JSON format (the de facto standard for mobile apps) and a common output is needed, please find the the suggested format below.

JSON Files
The file type for JSON files is ".json"
The MIME type for JSON text is "application/json"


    {
      "CountyMotions": {
        "motion": [
          {
            "id": "1",
            "title": "Utformningen av Skurubron",
            "author": "Christina Ståldal, Mikael Carlsson och Johan Kjellman (NL)",
            "proposalText": "Miljö- och stadsbyggnadsnämnden föreslår att kommunfullmäktige avslår att utreda förutsättningarna för att bygga förskolan eftersom det.....",
            "dateOfVoting": "2013/04/15",
            "supportDocuments": "url, url"
    
          },
          {
            "id": "2",
            "title": "",
            "author": ""
          },
          {
            "id": "3",
            "title": "",
            "author": ""
          }
        ]
      }
    }

Best practice building a JSON API


1. Support gzip compression
  
2. Provide a useful error message

Sources: [Best Practices for Designing a Pragmatic RESTful API](https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api)