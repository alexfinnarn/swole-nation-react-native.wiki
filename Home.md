Welcome to the wiki of your dreams...or at least the wiki of your naps. You will learn all the behind-the-scenes information of the Swole Nation app here, and you will help to grow and make both the wiki and the app more awesome.

## User Guide

There is a separate guide for users: https://github.com/alexfinnarn/swole-nation-react-native/wiki/User-Guide

## App Dependencies

Swole Nation is a React Native application. Originally, the app was built with the Expo project, ejected from the Expo app, and then migrated to a vanilla `react-native init` instance.

Other than React Native, the main dependencies are:
- `redux` and `redux-persist` - used for state management and persisting data between app loads
- `react-navigation` - provides a router to navigate between screens
- `react-native-tts` - used to provide a voiced reminder between sets
- `react-native-background-timer` -  allows running tasks via intervals when the app is in the background
- `react-native-splash-screen` - used to make the app loading experience not so awful
- `react-native-webview` - loads the user guide hosted here on GitHub

## Container and Presentational Components

This app uses the common container vs presentational component strategy. A presentational component doesn't know anything about how the rest of the app functions and is strictly concerned with the UI of the current screen. The data for a presentational component is passed down by a container component which knows how to grab the data from the Redux store.

In this fashion, the presentational components can be unit tested in isolation by injecting the data needed to render the component and mocking any handlers triggered via user interaction. If the Redux store is replaced, the presentational components don't need to be refactored. Similarly, someone could work on a presentational component with the guarantee that the data signature from the container component won't change.

Currently, the presentational components also know about the navigation element, but I think navigating is okay to place within the presentational components since navigation knowledge is inherently tied to the UI. Navigation should be moved to the container components in the future.

In this app, the container components are suffixed with "Provider".

Example:
- **src/components/exercises/ExercisesList.js** - Presentational component
- **src/components/exercises/ExerciseListProvider.js** - Containter component

## Transformers

Potentially the most interesting part of this application is the concept of transformers. Transformers are very simple in concept, however, they usually aren't included in features of exercise apps. Most apps I see include all the available workouts for you, and then if you want to make a change to a workout or part of a workout, you have to click around many places.

With transformers, you would be able to chain together modifications like "+5 pounds to the main exercises" with "increase planks +30 seconds" from a free tagging section. Each transformer acts on the session in order based on a declared weight. Essentially, it is like an event emitter/subscriber system.

This will allow users to add their own transformations easily and chain them together. As the concept solidifies, I hope to make it pretty intricate and adaptable over time. So, you could add AI into the mix by decreasing or increasing your exercise workload based on how well you are sleeping...sleeping data provided by another app.

At this point, the concept of transformers is quite nebulous, but it fits with one of my goals of building an app that adapts to you rather than you having to manually adjust everything and read the entire app user guide.

> People need to be nudged to be their healthiest, best self. Transformers aim to help with that nudge in a very democratic and organic way.

## Testing

For testing, the basic Jest library is used. `react-test-renderer` does the heavy lifting of rendering the React components and `react-native-testing-library` allows for querying the rendered components.

### Assertions

```js
// Assert correct choice selected in Picker component.
const element = renderer.getByTestId('workout-picker');
expect(element.props.selectedValue).toBe('DAwJBQEMAA0');

// Test that navigation methods are called via mocks when a button is pressed.
const navigationButtons = instance.findAllByType(TouchableOpacity);
fireEvent(navigationButtons[0], 'press');
expect(navigation.navigate).toHaveBeenCalledWith('SessionsList');
```

You should read the Jest documentation for more details on test syntax, but the current tests usually assert that text appears in the right location of the screen or certain methods are called when a button is pressed. 

### Strategy

Each presentational component is tested in isolation thinking about what the user can interact with on the screen. The Redux store is tested in isolation passing actions into the reducer and verifying the reduced state. This leaves the "connector" container/provider components untested. 

I chose to do it this way since I plan to add functional, E2E tests later that will test the entire app without any testing doubles. I personally feel it is cleaner, to only test the the "system under test" rather than the collaborators. I trust that testing behavior from the unit level all the way up the the entire app is better than figuring out how to stub out coupled dependencies.