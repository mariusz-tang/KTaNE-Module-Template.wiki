The main script contains many useful comments indicating how to use the different methods, as well as links to ModKit and Twitch Plays documentation. I will briefly cover some extra things here.

# Fields

There are six fields already declared in the script:

```csharp
// ! Remove KMBombInfo and KMAudio if not used.
private KMBombInfo _bombInfo;
private KMAudio _audio;
private KMBombModule _module;

// * _isSolved should be kept even if not needed, to help with future souvenir implementation.
private static int s_moduleCount;
private int _moduleId;
private bool _isSolved;
```

The first three are set to the `KMBombInfo`, `KMAudio`, and `KMBombModule` components on the module prefab, respectively:

* `_bombInfo` can be used to query information about the bomb containing the module, such as the edgework, starting time, time left, and the number of strikes. It also has the event handlers `OnBombExploded` and `OnBombSolved`. Remove this field and the `KMBombInfo` component if your module does not use any of this information.
* `_audio` provides an interface to the game's audio system, with methods like `PlaySoundAtTransform`. Remove this field and the `KMAudio` component if your module does not play sounds, or plays them without using the game's system, such as by using Unity's `AudioSource` component.
* `_module` is used to tell the game about the module (we set the `Module Type`, `Module Display Name`, and `RequiresTimerVisibility` fields in the inspector), and to communicate to the game when the module should solve or strike. It has the `OnActivate`, which is called when the lights turn on. **The `KMBombModule` component is required for the game to recognize the module as a module**.

For more information, see the [Community ModKit Documentation](/Qkrisi/ktanemodkit/wiki).

In addition to these, `s_moduleCount` and `_moduleId` are used to differentiate different instances of the module in log files when multiple appear on a bomb or in a session, and `_isSolved` is used to keep track of the module's solve state. This is useful for disabling buttons after a solve, and it's helpful for future Souvenir implementation.

# Methods

The script contains several empty methods, which should be removed if not needed.

```csharp
// * Start is called after Awake has been called on all components in the scene, but before anything else.
// ! Things like querying edgework need to be done after Awake is called, eg. subscribing to ModuleButton.Selectable.OnInteract.
private void Start() { }

// * KMBombModule.OnActivate is called once the lights turn on.
private void Activate() { }

// * Update is called every frame. I don't typically use Update in the main script.
// ! Do not do resource-intensive tasks here, they will be called every frame and can slow the game down.
private void Update() { }

// * OnDestroy is called when the module is 'destroyed'.
// * Examples of when this happens include when the bomb explodes, and if the player quits to the office.
// * Sometimes, it helps to run code at these times, for example to stop looping sounds.
private void OnDestroy() { }

// * These are quite self-explanatory.
private void OnBombExploded() { }
private void OnBombSolved() { }
```

In the `Log` method, change the text in the logging tag (the part in square brackets) to match the module name, then remove the `throw` statement underneath, as shown:

```csharp
public void Log(string message) {
    Debug.Log($"[Module Name #{_moduleId}] {message}");
}
```

# Twitch Plays

For information about the Twitch Plays part of the template, see the Twitch Plays support section, and see the [Twitch Plays Documentation](/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support).