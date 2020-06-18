# Table of Content
* [Section 1](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-1-getting-started): Getting Started
* [Section 2](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-2-diving-into-the-basics): Diving into the Basics
* [Section 3](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-3-debugging-react-native-apps): Debugging React Native Apps
* [Section 4](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-4-components-styling-layouts---building-a-guess-a-number-app): Components, Styling, Layouts - Building a **Guess a Number App**
* [Section 5](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-5-responsive--adaptive-user-interface-and-apps): Responsive & Adaptive User Interface and Apps
* [Section 6](https://github.com/kitiya/react-native-review/wiki/RN---The-Practical-Guide-2020#section-6-navigation-with-react-navigation): Navigatoin with React Navigation - Building The **Tasty Recipes App**

# Section 1: Getting Started
## 7. Creating Our First React Native App

To create a React Native app, run the `expo init` command, and select a blank template:
```
$ expo init rn-first-app
$ cd rn-first-app
$ npm start
```

# Section 2: Diving into the Basics

# Section 3: Debugging React Native Apps

# Section 4: Components, Styling, Layouts - Building a guess a number app
## 83. ScrollView & Flexbox
* Using **`contentContainerStyle`** to style the `<ScrollView />` or `<FlatList />`
* Using **`flexGrow: 1`** in the <ScrollView /> to take up as much space in the same way as `flex: 1`. However, `flexGrow` is more flexible that it will reserve properties we have in the `<ScrollView />` component.

## 84. Using `FlatList` instead of `ScrollView`
* **REVIEW NEEDED*****

## 85. Section Summary
![Core Component & Styling Summary](https://i.imgur.com/UwOc1bV.png)

# Section 5: Responsive & Adaptive User Interface and Apps
## 90. Introducing the Dimensions API
You can get the application window's width and height using the following code:

```js
import { Dimensions } from 'react-native';

const windowWidth = Dimensions.get('window').width;
const windowHeight = Dimensions.get('window').height;
```

## 91. Using Dimensions in `if` checks
```js
// approach #1: inside styles
width: Dimensions.get("window").width > 500 ? "60%" : "80%",

// approach #2: inside a JSX component
<Card style={Dimensions.get('window').height > 600 ? styles.container : styles.containerSmall} />

// approach #3: inside JS code
if (Dimensions.get('window').height > 600) {
  return <View>{ // content }</View>
}
return <View>{ // small content }</View>
```

## 92. Calculating Sizes Dynamically

```js
// Set top margin to 3% of the device's height
marginTop: Dimensions.get("window").height * 0.03
```

## 93. Problems with Default Device Orientations
Changing the "**orientation**" config in the `app.json` file
* `"portrait"`: portrait view only
* `"default"`: allows both portrait and landscape views.

```json
"expo": {
  "orientation": "portrait",
  "orientation": "default",
}
```

## 94. Controlling Orientation & Using the KeyboardAvoidingView
[`KeyboardAvoidingView`](https://docs.expo.io/versions/latest/react-native/keyboardavoidingview/) is a component to solve the common problem of views that need to move out of the way of the virtual keyboard. It can automatically adjust either its height, position, or bottom padding based on the position of the keyboard.

Example usage:
```js
import { KeyboardAvoidingView } from 'react-native';

// iOS works well with behavior='position'
<KeyboardAvoidingView behavior="position" keyboardVerticalOffset={0}>
  //... your UI ...
</KeyboardAvoidingView>

// Android works well with behavior='padding'
<KeyboardAvoidingView style={styles.container} behavior="padding" enabled>
  //... your UI ...
</KeyboardAvoidingView>
```

## 95. Listening to Orientation Changes
When using `Dimensions.get("window").width` in the `StyleSheet` below, the device's dimensions are calculated only when the app starts and doesn't adjust when our screen size changes i.e. from portrait to landscape view.

```js
const styles = StyleSheet.create({
  button: {
    // this code only runs once in our app lifecycle
    width: Dimensions.get("window").width / 4,
  },
  
});
```

To keep track of device orientation dynamically, we need to use `useState` and `useEffect` in our javascript code.

```js
  const [buttonWidth, setButtonWidth] = useState(
    Dimensions.get("window").width / 4
  );

  // executed everytime the screen's orientation changes
  useEffect(() => {
    const updateLayout = () => {
      setButtonWidth(Dimensions.get("window").width / 4);
    };

    Dimensions.addEventListener("change", updateLayout);

    return () => {
      Dimensions.removeEventListener("change", updateLayout);
    };
  });

  <View style={ width: buttonWidth }>
    // <Button />
  </View>

```

## 99. Expo's `ScreenOrientation` API
[`ScreenOrientation`](https://docs.expo.io/versions/latest/sdk/screen-orientation/) from `expo` allows changing supported screen orientations at runtime, and subscribing to orientation changes. This will take priority over the `orientation` key in `app.json`.

### Installation
```
expo install expo-screen-orientation
```

### Example
```js
import * as ScreenOrientation from "expo-screen-orientation";

// example #1: from the magic number project
ScreenOrientation.lockAsync(ScreenOrientation.OrientationLock.PORTRAIT);

// example #2: from the documentation
async function changeScreenOrientation() {
  await ScreenOrientation.lockAsync(ScreenOrientation.OrientationLock.LANDSCAPE_LEFT);
}
```

## 100. Introducing the [Platform API](https://reactnative.dev/docs/platform-specific-code)
React Native provides two ways to organize your code and separate it by platform:
1. Using the Platform module.
1. Using platform-specific file extensions.

### Platform Module
React Native provides a module that detects the platform in which the app is running. You can use the detection logic to implement platform-specific code. Use this option when only small parts of a component are platform-specific.

`Platform.OS` will be `ios` when running on iOS and `android` when running on Android.

```js
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  height: Platform.OS === 'ios' ? 200 : 100,
  backgroundColor: Platform.OS === 'android' ? 'red' : 'blue',
});
```

## 101. Working with Platform.select() and Platform in "if" Checks
There is also a `Platform.select` method available, that given an object containing `Platform.OS` as keys, returns the value for the platform you are currently running on.

The code below will result in a container having `flex: 1` on both platforms, a red background color on iOS, and a blue background color on Android.

``` js
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    ...Platform.select({
      ios: {
        backgroundColor: 'red',
      },
      android: {
        backgroundColor: 'blue',
      },
    }),
  },
});
```

### Detecting the Android version
On Android, the `Platform` module can also be used to detect the version of the Android Platform in which the app is running:

```js
import { Platform } from 'react-native';

if (Platform.Version === 25) {
  console.log('Running on Nougat!');
}
```

### Detecting the iOS version
On iOS, the `Version` is a result of `-[UIDevice systemVersion]`, which is a string with the current version of the operating system. An example of the system version is "10.3". For example, to detect the major version number on iOS:

```js
import { Platform } from 'react-native';

const majorVersionIOS = parseInt(Platform.Version, 10);
if (majorVersionIOS <= 9) {
  console.log('Work around a change in behavior');
}
```

### Code Example
``` js
import { TouchableOpacity, TouchableNativeFeedback, } from "react-native";

  // Has opacity effect for iOS
  let ButtonComponent = TouchableOpacity;

  if (Platform.OS === "android" && Platform.Version >= 21) {
    // Has ripple effect for Android version 21 and above
    ButtonComponent = TouchableNativeFeedback;
  }

  <ButtonComponent activeOpacity={0.8} onPress={props.onPress}>
    <View style={styles.button}>
      <Text style={styles.buttonText}>{props.children}</Text>
    </View>
  </ButtonComponent>
```

## 102. Using Platform-specific Code Files
When your [platform-specific](https://docs.expo.io/versions/latest/react-native/platform-specific-code/#platform-specific-extensions) code is more complex, you should consider splitting the code out into separate files. React Native will detect when a file has a .ios. or .android. extension and load the relevant platform file when required from other components.

For example, say you have the following files in your project:

```
BigButton.ios.js
BigButton.android.js
```

You can then require the component as follows:

``` js
import BigButton from './BigButton';
```
React Native will automatically pick up the right file based on the running platform.

## 103. Using the `SafeAreaView`
The purpose of [`SafeAreaView`](https://reactnative.dev/docs/safeareaview) is to render content within the safe area boundaries of a device. It is currently only applicable to iOS devices with iOS version 11 or later.

``` js
import React from 'react';
import { StyleSheet, Text, SafeAreaView } from 'react-native';

export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <Text>Page content</Text>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
});

```


# Section 6: Navigation with React Navigation
## 107. Planning the App
![planning the app](https://i.imgur.com/3B6YF4L.png)

### Creating a new app

```
$ expo init rn-testy-recipes
$ cd rn-testy-recipes
$ npm start
```


## 108. Adding Screens
#### Created 5 screens
1. CategoriesScreen.js
1. CategoryRecipesScreen.js
1. RecipeDetailScreen.js
1. FavoritesScreen.js
1. FiltersScreen.js

#### Basic Template
```js
import React from "react";
import { View, Text, StyleSheet } from "react-native";

const FavoritesScreen = (props) => {
  return (
    <View style={styles.screen}>
      <Text>THE FAVORITES SCREEN...</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
});

export default FavoritesScreen;

```

## 109. Adding Fonts
### Adding "fonts" file to our project
* Create a "fonts" folder inside the "assets" folder
* Copy `.ttf` file into the fonts folder
   * `OpenSans-Bold.ttf`
   * `OpenSans-Regular.ttf`

### Code example in the `App.js` file
``` js
import React, { useState } from "react";
import { Text, View } from "react-native";
import * as Font from "expo-font";
import { AppLoading } from "expo";

const fetchFonts = () => {
  return Font.loadAsync({
    "open-sans": require("./assets/fonts/OpenSans-Regular.ttf"),
    "open-sans-bold": require("./assets/fonts/OpenSans-Bold.ttf"),
  });
};

export default function App() {
  const [fontLoaded, setFontLoaded] = useState(false);

  if (!fontLoaded) {
    return (
      <AppLoading
        startAsync={fetchFonts}
        onFinish={() => setFontLoaded(true)}
      />
    );
  }

  return (
    <View>
      <Text>Open up App.js to start working on your app!!!</Text>
    </View>
  );
}
```


## Expo Font
[expo-font](https://docs.expo.io/versions/latest/sdk/font/) allows loading fonts from the web and using them in React Native components.

### Installation
```
$ expo install expo-font
```
We use `expo` instead of `npm` to guarantee that we're installing the right version of the package for our Expo version

### `expo-font` API
``` js
import * as Font from 'expo-font';
```

#### [`loadAsync(object)`](https://docs.expo.io/versions/latest/sdk/font/#loadasyncobject)
A highly efficient method for loading fonts from static or remote resources which can then be used with the platform's native text elements.

##### Arguments of `loadAsync()` method
* `{[fontFamily:string]: FontSource }` -- A map of fontFamilys to FontSource

##### Example of `loadAsync()` method
``` js
await loadAsync({
  // Load a font `Montserrat` from a static resource
  Montserrat: require('./assets/fonts/Montserrat.ttf'),

  // Any string can be used as the fontFamily name. Here we use an object to provide more control
  'Montserrat-SemiBold': {
    uri: require('./assets/fonts/Montserrat-SemiBold.ttf'),
    fontDisplay: FontDisplay.FALLBACK,
  },
});

// Use the font with the fontFamily property
return <Text style={{ fontFamily: 'Montserrat' }} />;
```

##### Returns
The `loadAsync()` method returns a promise that resolves when the font has loaded. Often you may want to wrap the method in a `try/catch/finally` to ensure the app continues if the font fails to load.


#### `isLoaded` (another API)
#### `isLoading` (another API)

## `AppLoading` Component
[`AppLoading`](https://docs.expo.io/versions/v37.0.0/sdk/app-loading/) is a React component that tells Expo to keep the app loading screen open if it is the first and only component rendered in your app. Unless `autoHideSplash` prop is set to `false`, the loading screen will disappear and your app will be visible when the component is removed.

This is incredibly useful to let you download and cache fonts, logos, icon images, and other assets that you want to be sure the user has on their device for an optimal experience before rendering and they start using the app.

### `AppLoading` API
``` js
import { AppLoading } from 'expo';
```

### `AppLoading` Props
The following props are recommended, but optional for the sake of backwards compatibility.

* `startAsync` (function) -- A `function` that returns a `Promise`, and the `Promise` should resolve when the app is done loading required data and assets.
* `onError` (function) -- If `startAsync` throws an error, it is caught and passed into the function provided to `onError`.
* `onFinish` (function) -- (Required if you provide `startAsync`). Called when `startAsync` resolves or rejects. This should be used to set state and unmount the `AppLoading` component.
* `autoHideSplash` (boolean) -- Whether to hide the native splash screen as soon as you unmount the `AppLoading` component.