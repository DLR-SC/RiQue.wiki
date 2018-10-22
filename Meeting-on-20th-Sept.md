### Convert information in database into small letters so it won't cause problems for querying
### Connect rasa nlu with rasa core

### Queries structure something should be like this:
---
* * **Request**: Show me general information about project
* * **Response**:  It should show following information: 
![generalinfo](https://user-images.githubusercontent.com/25647309/45821270-09a4d780-bce9-11e8-89b9-0d4963182a44.png)
* * **Request**: Show me all bundles of the project
* * **Response**: It should display information of all bundles
![bundles](https://user-images.githubusercontent.com/25647309/45821435-7d46e480-bce9-11e8-943f-45fd39eabbac.png)
* * **Request**: What are the imports of ```RCE Excel Component GUI ``` Bundle?
* * **Response**:  
![imports](https://user-images.githubusercontent.com/25647309/45821624-f1818800-bce9-11e8-8811-f6313dc9f490.png)
---
### Hololens will communicate with RasaCore using via a webRequest parsing the JSON response. The response format will be ``` ["recipient_id":"default", "text":{query: "MATCH ...", command: "showInformation"}]```.
The Reason for this format are the commands that do not connect to database like "Help" or "Hide Exports".
