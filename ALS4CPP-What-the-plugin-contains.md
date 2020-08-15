ALSV4_CPP C++ Classes
* **Character/ALSBaseCharacter**: Is one of the most important classes of the system. It's a subclass of Unreal Engine ACharacter class. It contains:
  * the setup of the player input - SetupPlayerInputComponent() function
  * the update of character movement while on ground, mantle checks and ragdoll - Tick() function
  * set of movement state, gait, actions, stance
  * rotation mode, updating rotations in air and on ground
  * update of mantle
  * switch of camera modes
* **Character/ALSCharacter**: It's a subclass of ALSBaseCharacter. This class just has the purpose to demonstrate that you can specialize ALSBaseCharacter class in subclasses to add some specific functionality. In principle all stuff contained here can go in ALSBaseCharacter. It contains:
  * functionality to attach an object to the hand of the character (example torch) - AttachToHand() function
* Character/ALSCharacterMovementComponent
* Character/ALSPlayerCameraManager
* Character/ALSPlayerController
* AI/ALSAIController
* AI/ALS_BTTask_GetRandomLocation
* AI/ALS_BTTask_SetFocusToPlayer
* Animation/ALSCharacterAnimInstance
* Animation/ALSPlayerCameraBehaviour
* Animation/Notify/*
* Library/ALSMathLibrary

ALSV4_CPP Content
* Audio
* Blueprints
* CharacterAssets
* Data
* Environment
* Levels
* Props
