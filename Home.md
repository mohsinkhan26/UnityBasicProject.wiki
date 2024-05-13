# Unity Basic Project #

A boilerplate project that many games could take advantage of. As it is a basic Unity project to start with. I used some portions of it in my game projects, now writing it so that it's more usable in projects to come.

Also, It is structured properly with the namespace that it would not conflict with your code at any time.

### Module/Feature list: [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)
* **[Singleton](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/Singleton.cs)** - generic singleton which can be used to implement managers
* **[TaskQueue](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/TaskQueue.cs)** - allows you to execute the tasks in Queue, without interrupting the previous task
* **[SceneController](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Managers/SceneController.cs)** - which should be used to switch scenes
* **[ReportEmail](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/ReportEmail.cs)** - email reporting module which allows you to mail console data to a given email address. Also you can test it in `Editor`
* **[OTPEmail](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/OTPEmail.cs)** - send OTP on passed Email from client side. Also you can test it in `Editor`
* **[TimeElapse](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/TimeElapse.cs)** - restrict game to send too frequent server calls, delay to update according to given delay
* **[GameLogger](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/GameLogger.cs)** - allows you to log with a lot of features like color, timestamp, italics, bold, etc.
* **[MonoExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/MonoExtension.cs)** - includes a lot of extension methods like InvokeExtension, UpdateExtension, AlphaFade etc.
* **[CountDown](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/CountDown.cs)** - using `IEnumerator` display timer which can set in Text/TMP_Text component and also returns the text with a boolean saying still counting or not
* **[CountDownUpdate](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/CountDownUpdate.cs)** - using `Update` display timer which can set in Text/TMP_Text component, returns the text with a boolean saying still counting or not and with remaining time
* **[ToggleBehaviour](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Helpers/ToggleBehaviour.cs)** - allows you to enable & disable components, especially use it in your UIs
* **[CanvasHelperCustom](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Helpers/CanvasHelperCustom.cs)** - for notch devices, better to have the safe area to be used in UI
* **[WebAudioClip](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Helpers/WebAudioClip.cs)** - allows you to download audio file from given URL
* **[WebData](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Helpers/WebData.cs)** - allows you to download text data from given URL
* **[MonoDirect](https://gitlab.com/general-basic-projects-private/library-projects/unity-basic-project/tree/master-upm-proj/Unity%20Project/Packages/MK%20Unity%20Basics/Samples~/MonoDirect/)** - *Deprecated due to ECS* - solution to Monobehaviour function callbacks (called through reflections) which can be slow in most cases and could be the reason for lag

### Editor Module/Feature list: [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)
* **[ButtonTMPExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/ButtonTMPExtension.cs)** - extended Button component with TMP_Text and Animator field added
* **[TextExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/TextExtension.cs)** - extended Text component with text Id and Animator field added
* **[ToggleExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/ToggleExtension.cs)** - extended Toggle component to add support for Text and TextExtension to edit text of Toggle, Animator 
* **[ToggleInputExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/ToggleInputExtension.cs)** - extended Toggle component to add support for InputField, Animator 
* **[SliderTMPExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/SliderTMPExtension.cs)** - extended Slider component to add support for Label to edit TMP_Text of Slider, Value and Animator 
* [Anchors selected UI to corners](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Editor/Common/Scripts/Utilities/Anchor.cs)
* [RectTransformExtensions](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Editor/Common/Scripts/Utilities/RectTransformExtensions.cs)
* [Anchors selected UI to corners](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Editor/Common/Scripts/Utilities/Anchor.cs)
* Find [gameObjects which have missing scripts](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Editor/Common/Scripts/Utilities/FindMissingScripts.cs)
* Find [nested gameObjects which have missing scripts - recursively](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Editor/Common/Scripts/Utilities/FindMissingScriptsRecursively.cs)
* [Pivot set](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Editor/Common/Scripts/Utilities/SetPivot.cs)

### Mini Useful/Handy Functions list: [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)
* **[GameUtilities](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/GameUtilities.cs)**
* [x]  Enum parsing from string and int
* [x]  Find mid-Point of passed two vectors
* [x]  Parabolic path of the passed source and destination vector
* [x]  Get Supported RenderTextures list
* [x]  Get Supported Alpha RenderTextures list with formats
* **[Utility](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Utilities/Utility.cs)**
* [x]  JSON Conversions From/To JSON
* [x]  Time in seconds 
* [x]  Unix Time
* [x]  Get passed time from now
* [x]  Get current timestamp in milliseconds
* [x]  Get time from now
* [x]  Time difference in seconds
* [x]  Convert time in seconds (double) into words
* [x]  Add days, hours, minutes, seconds in milliseconds
* [x]  Convert seconds to milliseconds and vice versa
* [x]  Date is already passed or not
* [x]  File existence at persistent data path
* [x]  Get persistent data path
* [x]  Get streaming assets path
* [x]  Remove children of the passed transform
* [x]  Disable children of the passed transform
* [x]  Disable GameObjects from the passed list
* [x]  Get Active Object from the list
* [x]  Get Active object from the list, if none then create one
* [x]  Get sprite from Texture2D
* [x]  Rotate Increment
* [x]  Valid email check using MailAddress class
* [x]  Valid email check for format using regex
* [x]  Internet connection check
* **[MiscExtension](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Extensions/MiscExtension.cs)**
* [x]  Case-sensitive string comparison
* [x]  Concatenate string with StringBuilder
* [x]  Get the first character of the sentence
* [x]  First part of string till defined separator
* [x]  Get file name without extension
* [x]  Reverse the passed string
* [x]  String is new in the list
* [x]  Add prefix to list
* [x]  Restrict text to limit
* [x]  Round decimal digits till specific digits after zero
* [x]  Check is Server codes
* [x]  Highlight text with bold or colors
* [x]  Return color from string with/without hash sign
* **[AcceptTextLimit](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/AcceptTextLimit.cs)** - turn red in case of unaccepted text limit
* **[ShowAppVersion](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/ShowAppVersion.cs)** - show app version on the UI
* **[BringToFront](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/BringToFront.cs)** - bring the UI to front `OnEnable`
* **[DeactivateOnAwake](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/DeactivateOnAwake.cs)** - deactivate gameObject on `Awake`
* **[DontDestroyOnLoad](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/DontDestroyOnLoad.cs)** - sets the gameObject as `DontDestroyOnLoad` in `Start`
* **[FPSDisplay](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/FPSDisplay.cs)** - shows FPS (frame per second) on UI using `OnGUI`
* **[On3DObjectSelection](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/On3DObjectSelection.cs)** - handy script to get the gameObject when selected/clicked
* **[SelfDestroy](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/SelfDestroy.cs)** - gameObject destroy itself after passed time, handy for the particles
* **[CustomParticleSystem](https://github.com/mohsinkhan26/UnityBasicProject/tree/master-upm/Runtime/Common/Scripts/Miscellaneous/CustomParticleSystem.cs)** - custom particle system to edit features programmatically at run time

### Usage [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)
* Just download the project or released plugin version
* put/import it into your project
* And start using the basic listed features
* ***OR*** RECOMMENDED: You can import from Package Manager by selecting the git option with URL using `master-upm` branch [https://github.com/mohsinkhan26/UnityBasicProject.git#master-upm](https://github.com/mohsinkhan26/UnityBasicProject.git#master-upm)
* ***OR*** You can use this project as the starting point of your project

### TODO [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)
* A lot to come, stay tuned

### Special Thanks [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)
* All the users who point mistakes and reported issues
* All the users who provide feedback and suggestions to improve


## Thanks for your support! [TOP](https://github.com/mohsinkhan26/UnityBasicProject/wiki#unity-basic-project)