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



## Testing

### Dependencies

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

 

Mocks are used in these tests over stubs since the plan is to add functional, E2E tests that cover t