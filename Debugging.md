<b>React Devtools</b>: This allows you to inspect a certain component, namely all of it's props as well as it's component state. If you have a piece of the component state which is a boolean, it lets you click it to toggle it and see how your app reacts when it changes. Great feature.

Chrome Devtools Allows you to see all your console outputs, use breakpoints, pause on debugger; etc. Standard debugging features. If you right click the area where your actions are listed in Redux Devtools and select 'Allow Network Inspect', you can then inspect your API calls in the network tab of Chrome Devtools.

--------------------------------------------------------------------------------------------------
For IOS $ react-native log-ios
For Android $ react-native log-android
(OR)

<b>Debugging React Native Apps</b>
-------------------------------------------------------------
<pre>
To debug the javascript code of your react app do the following:
>Run your application in the iOS simulator.
>Press Command + D and a webpage should open up at http://localhost:8081/debugger-ui. (Chrome only for now) or use the Shake Gesture
>Enable Pause On Caught Exceptions for a better debugging experience.
>Press Command + Option + I to open the Chrome Developer tools, or open it via View -> Developer -> Developer Tools.
>You should now be able to debug as you normally would.
</pre>
-------------------------------------------------------------
Unable to install react-native project using yarn.Command yarn add react-native --exact failed.
Sol)Issue the below command.
npm config set registry "https://registry.npmjs.org"



