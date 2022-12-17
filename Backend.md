The backend server is responsible for performing any compute tasks including translating models into Julia code. The server implements the API described in the REST API document in this wiki.

### Brief overview
- The main class implementing the server logic is in Server.ts. 
  - Has an object containing the paths of any julia model results that have been successfully computed.
  - When `/getModelResults` endpoint is queried, searches in the object and returns depending on whether the results were found.
  - Results are only deleted when its ID is reused. In that case only the path is deleted and the file still remains on the server.
- The logic implementing translation from FirebaseDataComponents into JuliaComponentData happens in JuliaComponentDataBuilder. 
- JuliaComponentData objects are then sent into a JuliaGenerator to be translated into a string representing the Julia code for that model. 
- If the request was for interpretation of the model, then Julia code is sent to a ComputeModelTask which performs the task. 