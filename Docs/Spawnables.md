# ![Icon](Images/crate-ball.png) Spawnable Crate
Spawnable Crates are physical objects that have at least one rigidbody and can be spawned from the aptly named CrateSpawner component.  

### Accessing BONELAB Spawnables Content

If the Marrow SDK has correctly detected your BONELAB install location, then the Asset Warehouse will automatically be populated with the External Pallet: `BONELAB Content`, allowing for any vanilla BONELAB content to be included in your project.

- See the [Getting Started](Home#getting-started) section for details if you have any game install discovery issues.

![Image](Images/bonelab_content_pallet.png)

### Creating Custom Spawnables is not currently supported.

## Adding a CrateSpawner to the Level

### Best Practice Tip: CrateSpawners should be children of the Zones that spawn them.

Note: Gizmos must be enabled in the scene view to see CrateSpawners correctly!

#### First Method - Asset Warehouse Drag & Drop

Open the Asset Warehouse (Top left warehouse icon on the Unity toolbar). This will show you all your pallets and crates, whether in the project or from dependencies.

1. Find the pallet from which you'd want to spawn a spawnable crate from and locate the desired crate. Alternatively use the search at the top to directly find the desired crate.
2. Once you have your crate found that you want to spawn, simply drag and drop it from the Asset warehouse window into the scene view. This will automatically create a new GameObject with the CrateSpawner component with the selected `Spawnable Crate Reference`. (Note: If this item is a Fixture, you must drag in the fixture itself to make sure it's fully setup, not the spawnable crate for it)
3. Adjust the CrateSpawner in the hierarchy so it is a child of the linked Zone in which it resides.

#### Second Method - GameObject menu

1. Select `GameObject -> MarrowSDK -> Crate Spawner` from the menu.
2. Open the selection picker using the circle button to the right of the `Spawnable Crate Reference` field and select the desired Spawnable.
3. Adjust the CrateSpawner in the hierarchy so it is a child of the linked Zone in which it resides.

#### Optional: If the Crate Spawner should not automatically trigger when an activator (usually the player) triggers its Zone Link, set the Crate Spawner to `Manual Mode` and set up a [Zone Event](ZoneEvents).  
