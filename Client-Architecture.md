The frontend is a fat client with React. In order to have clean code and strong separation of concerns,
the client uses redux to manage application state. With redux, there are a few main roles
which control the flow of data through the application.
* Store. The redux store holds the state of the whole application.
* Containers. The containers are what map actions and store state into various React components.
* Components. The components are aware of the store state which their parent container passes in through props.
Additionally, they can call actions that their parent container passes through props.
* Actions. These are for the actual business logic. A component typically calls an action which in turn may interact with an api, perform work, and dispatch more actions.
* Reducers. The reducers respond to the dispatched actions and modify the store. They should not perform work themselves and instead should simply translate the actions into the expected change in the store.

For more detailed (and likely better) explanations, please view the following resources or read my code for examples.
Additionally, feel free to contact me directly to help out.
* Redux docs: https://redux.js.org/
* Redux with react: https://redux.js.org/basics/usage-with-react