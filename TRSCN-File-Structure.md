Based on leaked Information it is known that the Maps for Pokémon Scarlet and Pokémon Violet where created with Unity and then exported in to the Flatbuffer file format used by the game engine.

Therefore the structure of the file format is similar to how Unity handles Scenes.\
The Hierarchy therefor is a node tree structure.

There are many different types of nodes:
 * pe_AmbientWindComponent
 * pe_AnimationContainerComponent
 * pe_AudioComponent
 * pe_AudioGeneratorComponent
 * pe_AudioJointComponent
 * pe_AudioPlayerComponent
 * pe_FlatbuffersDataComponent
 * pe_InputEventTriggerComponent
 * pe_LightForWeather
 * pe_OffScreenComponent
 * pe_ParticleAudioComponent
 * pe_SimpleNode
 * pe_TextComponent
 * pe_UikitManagerComponent
 * pe_UikitViewComponent
 * pe_WeatherEffect
 * SubScene
 * ti_AIPerceptualComponent
 * ti_CaptureComponent
 * ti_DynamicExclusionComponent
 * ti_EnvSoundComponent
 * ti_FieldAttributePickerComponent
 * ti_FieldPokemonComponent
 * ti_ModelDitherFadeComponent
 * ti_PokemonModelComponent
 * ti_PokeVoiceComponent
 * trinity_AnimationComponent
 * trinity_CameraAnimationComponent
 * trinity_CameraEntity
 * trinity_CharacterCreationComponent
 * trinity_CharacterCreationMasterComponent
 * trinity_CollisionComponent
 * trinity_CollisionEventTriggerComponent
 * trinity_CombineLODEntity
 * trinity_CompoundCapsuleShape
 * trinity_CompoundPencilShape
 * trinity_DecalComponent
 * trinity_EnvironmentParameter
 * trinity_GrassCollisionComponent
 * trinity_GridStremingGroup
 * trinity_GroundPlaceComponent
 * trinity_LayoutCommonResourceComponent
 * trinity_LayoutComponent
 * trinity_LightApplierComponent
 * trinity_LightDirectApplierComponent
 * trinity_Locator
 * trinity_ModelComponent
 * trinity_ModelCullingSetting
 * trinity_ModelInstancerComponent
 * trinity_ModelLodSetting
 * trinity_NavigatorComponent
 * trinity_NavmeshComponent
 * trinity_ObjectSwitcher
 * trinity_ObjectTemplate
   * component similar to Prefabs in Unity, can instantiate other types of nodes
   * Editor window has a button to switch between the ObjectTemplate and its dynamic Object
 * trinity_OverrideSensorData
 * trinity_ParticleComponent
 * trinity_PropertySheet
   * component to store a list of values in different types
 * trinity_SceneController
 * trinity_SceneObject
   * component representing a 3d model being placed in the scene
 * trinity_SceneObjectReference
 * trinity_ScenePoint
   * component representing a simple point in the scene
 * trinity_ScriptComponent
   * component to link and run lua code
 * trinity_StreamingPoint
 * trinity_TerrainCollision
 * trinity_TerrainEntity
 * trinity_TerrainStreamingSetting
 * trinity_TerrainTreeTemplate
 * trinity_TerrainTreeTemplateRoot
 * trinity_TextureBufferComponent
 * trinity_VATComponent
