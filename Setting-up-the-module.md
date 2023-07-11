This page is more suited for people with experience in Unity.
If you are using the template, the steps on this page have already been done for you, so feel free to skip.

<hr/>

In Unity, drag the `TestHarness` prefab from the `TestHarness` folder into the scene.

From the Hierarchy, create an empty `GameObject` and name it to match your module, then add `KMBombInfo`, `KMAudio`, `KMBombModule`, and `KMSelectable` components to it. Fill in the `Module Type` and `Module Display Name` fields of the `KMBombModule` to match the name of your module. You should also create a new script and assign add it as a component so you can customise the module.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/3de90c4e-fbfb-46ff-912c-900b9f464319)

Navigate to `Assets > KMAssets > Models > Components`, and drag the `Component_PuzzleBackground` or `Component_Needy_Background` prefab into your module object as appropriate. Make sure its `Position` is `0, 0, 0`, and set its `Rotation` to `0, 180, 0`. Feel free to remove the attached `Animator` component.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/60beff3f-29a0-4ef3-99eb-484ec80e1986)

Add the `Component_Highlight` prefab (in the same folder) to the module, making sure its `Position` and `Rotation` are both set to `0, 0, 0`. Remove the attached `Mesh Renderer`, and add a `KMHighlightable` component, setting the `Highlight Scale` field to `1, 1, 1`.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/0ff91fbc-4850-47b8-bc59-3a5d3a8a9c0d)

Add a `Status Light Parent` object to the module with a `KMStatusLightParent` component attached, and set its `Position` to `0.075167, 0.01986, 0.07605701`.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/d78cd344-0a53-42ee-98fc-a0194561330a)


I recommend keeping the three components we just added in another empty object inside the parent, for organization purposes.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/cd224b59-8e35-49a6-a33b-d4eb504cbb0e)

Now, set the `Highlight` field in the module object's `KMHighlightable` component to the `Component_Highlight`'s `KMHighlightable` component.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/078fbf5f-21f8-459d-a007-01001c084719)

When you press play, a test bomb should appear, and the module should be highlightable. **You will not be able to actually select the module until you have added a selectable button to it**.

![image](https://github.com/TheKuroEver/KTaNE-Module-Template/assets/121342646/79675b74-d9e4-469d-839c-c5294c398430)

Finally, create a prefab out of the module object by dragging it from the Hierarchy into the Project tab.