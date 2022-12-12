## UI

The UI allows the user to authenticate. Once successfully authenticated, the user is shown a list of all *sessions* currently in the system. A session represents the current state of a model canvas. Once a session is selected, the user is taken to the CanvasScreen, which allows them to edit the canvas elements collaboratively with any other user who has selected the same session. There is currently no concept of ownership over a session, and no way to disallow a user from viewing or editing a session.

### Database communication
All communication with the Firebase database is handled through the FirebaseManager and FirebaseDataModel, found in the `data/` directory. 

### Entry
The entry point for the application is found in `index.tsx`, which simply creates an `App` component and displays the relevant screen. 

### Authentication And Session Selection
See LoginScreen and FirebaseManager for information about authentication. The only authentication available currently is through a Google account. Once the user is authenticated, show them the SessionSelectScreen which contains all of the session IDs and allows the chance to select one.

### Canvas
The Canvas uses Konva and thus the HTML5 Canvas component. This allows smooth user interaction as well as many utilities for drawing shapes, particularly lines and arrows. When a user selects a session, they are brought to a Canvas representing the current state of that model. The canvas is updated in real-time with any changes made by collaborating users. 

The canvas starts empty and subscribes to the component list for the selected session through the FirebaseDataModel. This is handled by the CanvasScreen component's state. When new data becomes available or the user interacts with a component, the CanvasScreen passes the component list as props to a child object of BaseCanvas. The type of canvas depends on the mode - i.e. it could be a MoveModeCanvas, EditModeCanvas, etc. Each subclass has behaviours unique to that mode.

Components are stored in the state as UiData types (e.g. StockUiData) which contains the raw information about the component and methods for making any computations necessary for rendering. The corresponding React elements (e.g. Stock) contain only the information necessary for React to render the component.

### Sub-Models
TODO

### Commands
TODO