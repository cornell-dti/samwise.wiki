## Current Setup Diagram

The frontend workflow can be summarized with the following ASCII art:

```text
     <------------ <------------ <---------------
     |                                          |
     |   (Supported by Firebase Auth)           |
     |      |                                   |
     \/     \/                                  |
[LoginBarrier] ------> (user not logged in) ----
    |
    | (when user logged in)
    |
    \/
(Initialize Firebase Listeners to create the following cycle)


Reactive Model

[Firestore Listeners] <------ (automatically notify) <----- [Firestore]
   |                                                           /\
   | (push changes to)                                         |
   |                          (add/update/delete documents in) |
   \/                                                          |
[Redux Store]                                      [Our Various Firestore Actions]
   |                                                           /\
   | (push changes to)                                 (calls) |
   |                                                           |
   -----------> [Our Various React Components] -------> ------->
```

Brief explanations:

- The [`LoginBarrier`](../frontend/src/components/Util/AppInit/LoginBarrier.tsx) component ensures
  that the user must log in to see the application component. Otherwise, only the login prompt
  screen will be shown.
- [Firestore Listeners](../frontend/src/firebase/listeners.ts) is a single subscriber function that
  sets up the connection between Firestore and redux store. It ensures the eventual consistency
  of state between these two storage systems by emmitting diff object to the Redux store.
- [Firestore Actions](../frontend/src/firebase/actions.ts) is a collection of functions that
  imperatively tells the Firestore how to efficiently perform some database operations to update the
  state based on user actions.
- Our Redux store has a fairly simple [reducer](../frontend/src/store/reducers.ts) thanks to the
  reactive model. It mostly just transforms the data and apply the diff given by Firestore listners.
  You can see the types of diff objects [here](../frontend/src/store/action-types.ts).
- Firestore does have some small latency, but that is negligible in most situations. Therefore,
  most of the time, the Redux store/Firestore represents the single source of truth. However, in
  cases where the user interactivity is high (Task Editor typing) and the latency is intolerable,
  we introduce some local cache that will be eventually invalidated by incoming Firestore data.

## Firestore & Redux Store

You can see the type definition of Firestore [here](../frontend/src/firebase/firestore-types.ts)
and type definition of redux store [here](../frontend/src/store/store-types.ts).

We have our Firestore and Redux Store to have almost the same shape. In this way, we can speed up
our development process by making as less data conversion as possible. We only have some slight
shape different when we absolutely need them.

## Components Hierarchy

Inside the [`src/components`](../frontend/src/components) folder inside the frontend folder, you
will see that the components are organized in these folders:

- [`TaskCreator`](../frontend/src/components/TaskCreator): the task creator component below the
  header.
- [`TaskView`](../frontend/src/components/TaskView): the main task view that contains both the
  focus view and future view, displaying different views based on application state.
- [`TitleBar`](../frontend/src/components/TitleBar): header of the application.
- [`UI`](../frontend/src/components/UI): some UI primitives that are specific to our design. It's a
  similar concept to Semantic UI.
- [`Util`](../frontend/src/components/Util): some complex utility components that are used across
  the entire app.
