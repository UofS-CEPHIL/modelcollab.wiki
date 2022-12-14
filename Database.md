## Database

Firebase stores its data as a huge JSON object and particular branches of that object are accessed by a path. For example the components for a particular session are stored at /components/<SessionId>.

The `database/` directory of the repository contains only 2 code files: FirebaseSchema.ts and FirebaseComponentModel.ts. It also contains a file called export.ts from which users of the database package are meant to import. This is a kind of strange system that we hope to improve in the near future. Essentially, the 2 code files decide what is available by exporting it in export.ts. Build the code with `npm run build` then import from `database/build/export`. 

The FirebaseSchema contains methods to create paths to the different portions of the database, so for example to get the path to a session's components, call `makeAllComponentsForSessionPath(sessionId)`. FirebaseComponentModel describes the schema for individual component objects like a Stock, Flow, sub-model, etc. as they are stored in the database. 

## Schema
```
{
    "components": {
        "Session Id": {
            "Component Id": {
                type: string,
                data: { depends on type }
            },
            ...
        },
        ...
    },
    "session-ids": [ "Session ID", ... ],
    "saved-models: {
        "Model ID": {
            "Component Id": {
                type: string,
                data: { depends on type }
            },
            ...
        },
        ...
    },
    "model-ids": [ "Model ID", ... ]
}
```

### Components
Components maps session IDs to the components for that session. Each session object has keys for each component including invisible ones, and values are objects corresponding to that component's data. This data has a field describing the type of component, and an object containing data for that object which depends on the specific type of object. See more about how different components store data by looking inside FirebaseComponentModel.ts.

### Session IDs
This is just a list of all the session IDs without any of their associated data. The reason we store this separately is that Firebase can only give an entire sub-tree when we query it, which means that to get the list of IDs from "components", we'd have to get all of the component data for all of the sessions and then throw away 99% of that data and keep only the session IDs. This allows us to make a faster queries and keep our tree structure flat as recommended by Google.

### Saved Models
This is like Components, except that these models can't be edited in real-time. This branch of the database represents the "model library" from which we can import.

### Model IDs
Same as Session IDs but for saved models, done for the same reasons.